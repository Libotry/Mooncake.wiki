## 1. 问题背景

在 HA failover 场景下，当 standby 提升为 primary 后，会通过 `RestoreFromStandbySnapshot` 恢复 metadata。恢复的 metadata 中可能包含：

1. **Segment 的 `te_endpoint`**：指向旧的 client/TransferEngine，格式为 `IP:Port`（例如 `127.0.0.1:16358`）
2. **Replica 的 `transport_endpoint`**：存储在 `Replica::LocalDiskDescriptor` 中，用于标识 client 的位置

这些 endpoint 可能已经失效：
- 旧的 client 已经断开或重启
- 旧的 TransferEngine 已经停止监听对应端口
- 网络连接已中断

当后续的 PUT/GET 操作尝试使用这些陈旧的 endpoint 时，会导致 `Connection refused` 错误。

## 2. 设计目标

1. **在 HA failover 后自动检测并清理陈旧的 endpoint**
2. **最小化对正常操作的影响**（异步、非阻塞）
3. **保持 metadata 的一致性**（更新 OpLog，通知 standby）
4. **提供可配置的参数**（超时时间、并发度等）

## 3. 设计方案

### 3.1 整体架构

```
RestoreFromStandbySnapshot()
  └─> ValidateAndCleanupStaleEndpoints() [异步触发]
       ├─> 收集所有需要验证的 endpoint
       ├─> 并发验证 endpoint 可达性
       ├─> 识别陈旧的 endpoint
       └─> 清理相关 metadata 并更新 OpLog
```

### 3.2 核心组件

#### 3.2.1 Endpoint 验证器（EndpointValidator）

负责检查 endpoint 是否可达。

**接口设计：**
```cpp
class EndpointValidator {
public:
    struct EndpointInfo {
        std::string endpoint;  // "IP:Port" 格式
        enum Type {
            SEGMENT_TE_ENDPOINT,     // Segment 的 te_endpoint
            REPLICA_TRANSPORT_ENDPOINT  // Replica 的 transport_endpoint
        } type;
        UUID segment_id;       // 如果 type == SEGMENT_TE_ENDPOINT
        std::string key;       // 如果 type == REPLICA_TRANSPORT_ENDPOINT
        size_t replica_index;  // 如果 type == REPLICA_TRANSPORT_ENDPOINT
    };

    struct ValidationResult {
        bool is_reachable;
        std::chrono::milliseconds latency;  // 连接延迟（如果可达）
        std::string error_msg;              // 错误信息（如果不可达）
    };

    // 验证单个 endpoint
    ValidationResult ValidateEndpoint(const EndpointInfo& endpoint_info,
                                     std::chrono::milliseconds timeout);

    // 批量验证 endpoints（并发）
    std::unordered_map<std::string, ValidationResult>
    ValidateEndpointsBatch(const std::vector<EndpointInfo>& endpoints,
                          std::chrono::milliseconds timeout,
                          size_t max_concurrent);
};
```

**实现细节：**
```cpp
ValidationResult EndpointValidator::ValidateEndpoint(
    const EndpointInfo& endpoint_info,
    std::chrono::milliseconds timeout) {
    // 1. 解析 endpoint（IP:Port）
    std::string ip;
    uint16_t port;
    if (!ParseEndpoint(endpoint_info.endpoint, ip, port)) {
        return {false, {}, "Invalid endpoint format"};
    }

    // 2. 创建 socket 并设置非阻塞模式
    int sock = socket(AF_INET, SOCK_STREAM, 0);
    if (sock < 0) {
        return {false, {}, "Failed to create socket"};
    }

    // 3. 设置 socket 为非阻塞模式
    int flags = fcntl(sock, F_GETFL, 0);
    fcntl(sock, F_SETFL, flags | O_NONBLOCK);

    // 4. 尝试连接
    struct sockaddr_in addr;
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_port = htons(port);
    inet_pton(AF_INET, ip.c_str(), &addr.sin_addr);

    auto start_time = std::chrono::steady_clock::now();
    int result = connect(sock, (struct sockaddr*)&addr, sizeof(addr));

    if (result == 0) {
        // 立即连接成功
        auto end_time = std::chrono::steady_clock::now();
        auto latency = std::chrono::duration_cast<std::chrono::milliseconds>(
            end_time - start_time);
        close(sock);
        return {true, latency, ""};
    }

    if (errno != EINPROGRESS) {
        close(sock);
        return {false, {}, "Connection failed: " + std::string(strerror(errno))};
    }

    // 5. 使用 select/poll 等待连接完成
    fd_set writefds;
    FD_ZERO(&writefds);
    FD_SET(sock, &writefds);

    struct timeval tv;
    tv.tv_sec = timeout.count() / 1000;
    tv.tv_usec = (timeout.count() % 1000) * 1000;

    result = select(sock + 1, nullptr, &writefds, nullptr, &tv);
    if (result > 0 && FD_ISSET(sock, &writefds)) {
        // 连接成功
        int so_error;
        socklen_t len = sizeof(so_error);
        getsockopt(sock, SOL_SOCKET, SO_ERROR, &so_error, &len);
        if (so_error == 0) {
            auto end_time = std::chrono::steady_clock::now();
            auto latency = std::chrono::duration_cast<std::chrono::milliseconds>(
                end_time - start_time);
            close(sock);
            return {true, latency, ""};
        }
    }

    // 连接超时或失败
    close(sock);
    auto end_time = std::chrono::steady_clock::now();
    auto elapsed = std::chrono::duration_cast<std::chrono::milliseconds>(
        end_time - start_time);
    return {false, elapsed, "Connection timeout or failed"};
}
```

#### 3.2.2 全局清理管理器（StaleEndpointCleanupManager）

负责协调整个清理流程。

**接口设计：**
```cpp
class StaleEndpointCleanupManager {
public:
    struct CleanupConfig {
        std::chrono::milliseconds validation_timeout{500};  // 单个 endpoint 验证超时
        size_t max_concurrent_validations{10};              // 最大并发验证数
        bool enable_async_cleanup{true};                    // 是否异步执行
        std::chrono::seconds async_delay{0};                // 异步执行的延迟时间
    };

    // 在 HA failover 后调用，进行全局清理
    void ValidateAndCleanupStaleEndpoints(MasterService* master_service,
                                         const CleanupConfig& config);

private:
    // 收集所有需要验证的 endpoint
    std::vector<EndpointValidator::EndpointInfo>
    CollectEndpointsToValidate(MasterService* master_service);

    // 验证并清理陈旧的 endpoint
    void ValidateAndCleanup(MasterService* master_service,
                           const CleanupConfig& config,
                           const std::vector<EndpointValidator::EndpointInfo>& endpoints);

    // 清理陈旧的 segment te_endpoint
    void CleanupStaleSegmentEndpoint(MasterService* master_service,
                                    const UUID& segment_id,
                                    const std::string& endpoint);

    // 清理陈旧的 replica transport_endpoint
    void CleanupStaleReplicaEndpoint(MasterService* master_service,
                                    const std::string& key,
                                    size_t replica_index,
                                    const std::string& endpoint);
};
```

**实现流程：**

```cpp
void StaleEndpointCleanupManager::ValidateAndCleanupStaleEndpoints(
    MasterService* master_service,
    const CleanupConfig& config) {
    if (config.enable_async_cleanup) {
        // 异步执行，避免阻塞 failover 流程
        std::thread cleanup_thread([this, master_service, config]() {
            if (config.async_delay.count() > 0) {
                std::this_thread::sleep_for(config.async_delay);
            }
            this->DoValidateAndCleanup(master_service, config);
        });
        cleanup_thread.detach();
    } else {
        // 同步执行
        DoValidateAndCleanup(master_service, config);
    }
}

void StaleEndpointCleanupManager::DoValidateAndCleanup(
    MasterService* master_service,
    const CleanupConfig& config) {
    LOG(INFO) << "Starting stale endpoint validation and cleanup after HA failover";

    // 1. 收集所有需要验证的 endpoint
    auto endpoints = CollectEndpointsToValidate(master_service);
    if (endpoints.empty()) {
        LOG(INFO) << "No endpoints to validate";
        return;
    }

    LOG(INFO) << "Collected " << endpoints.size() << " endpoints to validate";

    // 2. 并发验证 endpoints
    EndpointValidator validator;
    auto results = validator.ValidateEndpointsBatch(
        endpoints, config.validation_timeout, config.max_concurrent_validations);

    // 3. 统计结果
    size_t reachable_count = 0;
    size_t stale_count = 0;
    for (const auto& [endpoint, result] : results) {
        if (result.is_reachable) {
            reachable_count++;
        } else {
            stale_count++;
        }
    }

    LOG(INFO) << "Endpoint validation completed: "
              << reachable_count << " reachable, " << stale_count << " stale";

    // 4. 清理陈旧的 endpoint
    for (const auto& endpoint_info : endpoints) {
        const auto& result = results.at(endpoint_info.endpoint);
        if (!result.is_reachable) {
            LOG(WARNING) << "Detected stale endpoint: " << endpoint_info.endpoint
                         << ", error: " << result.error_msg;

            if (endpoint_info.type == EndpointValidator::EndpointInfo::SEGMENT_TE_ENDPOINT) {
                CleanupStaleSegmentEndpoint(master_service,
                                           endpoint_info.segment_id,
                                           endpoint_info.endpoint);
            } else {
                CleanupStaleReplicaEndpoint(master_service,
                                          endpoint_info.key,
                                          endpoint_info.replica_index,
                                          endpoint_info.endpoint);
            }
        }
    }

    LOG(INFO) << "Stale endpoint cleanup completed";
}
```

#### 3.2.3 Endpoint 收集逻辑

```cpp
std::vector<EndpointValidator::EndpointInfo>
StaleEndpointCleanupManager::CollectEndpointsToValidate(
    MasterService* master_service) {
    std::vector<EndpointValidator::EndpointInfo> endpoints;

    // 1. 收集所有 segment 的 te_endpoint
    {
        auto segments_result = master_service->GetAllSegments();
        if (segments_result.has_value()) {
            // 注意：需要扩展 SegmentManager 以支持按 segment_id 查询 segment
            // 这里假设可以通过 segment_name 或其他方式获取 segment 信息
            // 实际实现可能需要扩展 SegmentManager 接口
            ScopedSegmentAccess segment_access = 
                master_service->segment_manager_.getSegmentAccess();
            // TODO: 遍历所有 mounted segments，收集 te_endpoint
        }
    }

    // 2. 收集所有 replica 的 transport_endpoint
    {
        auto metadata_result = master_service->GetAllMetadata();
        if (metadata_result.has_value()) {
            for (const auto& key_metadata : metadata_result.value()) {
                for (size_t i = 0; i < key_metadata.replicas.size(); ++i) {
                    const auto& replica_desc = key_metadata.replicas[i];
                    if (replica_desc.is_local_disk_replica()) {
                        const auto& ld_desc = replica_desc.get_local_disk_descriptor();
                        if (!ld_desc.transport_endpoint.empty()) {
                            EndpointValidator::EndpointInfo info;
                            info.endpoint = ld_desc.transport_endpoint;
                            info.type = EndpointValidator::EndpointInfo::REPLICA_TRANSPORT_ENDPOINT;
                            info.key = key_metadata.key;
                            info.replica_index = i;
                            endpoints.push_back(std::move(info));
                        }
                    }
                }
            }
        }
    }

    return endpoints;
}
```

#### 3.2.4 清理逻辑

```cpp
void StaleEndpointCleanupManager::CleanupStaleSegmentEndpoint(
    MasterService* master_service,
    const UUID& segment_id,
    const std::string& endpoint) {
    // 1. 清空 segment 的 te_endpoint
    // 注意：需要扩展 SegmentManager 接口以支持更新 te_endpoint
    ScopedSegmentAccess segment_access = 
        master_service->segment_manager_.getSegmentAccess();
    // TODO: 更新 segment 的 te_endpoint 为空字符串

    // 2. 清理所有使用该 segment 的 MEMORY replicas
    // 这应该通过 ClearInvalidHandles 自动完成，但我们可以显式触发
    master_service->ClearInvalidHandles();

    LOG(INFO) << "Cleaned up stale segment te_endpoint: segment_id=" << segment_id
              << ", endpoint=" << endpoint;
}

void StaleEndpointCleanupManager::CleanupStaleReplicaEndpoint(
    MasterService* master_service,
    const std::string& key,
    size_t replica_index,
    const std::string& endpoint) {
    // 1. 获取 metadata
    MetadataAccessor accessor(master_service, key);
    if (!accessor.Exists()) {
        LOG(WARNING) << "Key not found during stale replica cleanup: " << key;
        return;
    }

    auto& metadata = accessor.Get();

    // 2. 检查 replica_index 是否有效
    if (replica_index >= metadata.replicas.size()) {
        LOG(WARNING) << "Invalid replica_index during cleanup: " << replica_index;
        return;
    }

    // 3. 检查 replica 类型是否为 LOCAL_DISK
    auto& replica = metadata.replicas[replica_index];
    if (replica.type() != ReplicaType::LOCAL_DISK) {
        LOG(WARNING) << "Replica is not LOCAL_DISK type during cleanup";
        return;
    }

    // 4. 移除该 replica
    metadata.replicas.erase(metadata.replicas.begin() + replica_index);

    // 5. 如果所有 replicas 都被移除了，删除整个 metadata
    if (metadata.replicas.empty() || !metadata.IsValid()) {
#ifdef STORE_USE_ETCD
        if (master_service->enable_ha_) {
            master_service->AppendOrPersistOrEnqueue(
                "CleanupStaleReplicaEndpoint(REMOVE)", OpType::REMOVE, key,
                std::string(), PendingMutationKind::CLEAR_ALL_REPLICAS);
        } else {
            master_service->AppendOpLogAndNotify(OpType::REMOVE, key);
        }
#else
        if (!master_service->enable_ha_) {
            master_service->AppendOpLogAndNotify(OpType::REMOVE, key);
        }
#endif
        accessor.Erase();
    } else {
        // 6. 更新 metadata（移除该 replica）
#ifdef STORE_USE_ETCD
        if (master_service->enable_ha_) {
            std::vector<Replica::Descriptor> remaining;
            remaining.reserve(metadata.replicas.size());
            for (const auto& r : metadata.replicas) {
                remaining.push_back(r.get_descriptor());
            }
            const std::string payload =
                master_service->SerializeMetadataForOpLogFromReplicaDescriptors(
                    metadata.client_id, static_cast<uint64_t>(metadata.size), remaining);
            master_service->AppendOrPersistOrEnqueue(
                "CleanupStaleReplicaEndpoint(PUT_END)", OpType::PUT_END, key,
                payload, PendingMutationKind::EVICT_MEM_REPLICAS);
        }
#endif
    }

    LOG(INFO) << "Cleaned up stale replica transport_endpoint: key=" << key
              << ", replica_index=" << replica_index << ", endpoint=" << endpoint;
}
```

### 3.3 集成点

#### 3.3.1 在 `RestoreFromStandbySnapshot` 后触发

```cpp
void MasterService::RestoreFromStandbySnapshot(
    const std::vector<std::pair<std::string, StandbyObjectMetadata>>& snapshot,
    uint64_t initial_oplog_sequence_id) {
    // ... 现有的恢复逻辑 ...

    LOG(INFO) << "Restored metadata from standby snapshot: restored_keys="
              << restored << ", initial_oplog_sequence_id=" << initial_oplog_sequence_id;

    // 触发陈旧 endpoint 清理（异步）
    if (enable_ha_) {
        StaleEndpointCleanupManager::CleanupConfig config;
        config.enable_async_cleanup = true;
        config.async_delay = std::chrono::seconds(5);  // 延迟 5 秒，等待系统稳定
        config.validation_timeout = std::chrono::milliseconds(500);
        config.max_concurrent_validations = 10;

        static StaleEndpointCleanupManager cleanup_manager;
        cleanup_manager.ValidateAndCleanupStaleEndpoints(this, config);
    }
}
```

#### 3.3.2 配置参数

在 `MasterServiceConfig` 中添加：

```cpp
class MasterServiceConfig {
public:
    // ... 现有配置 ...

    // 陈旧 endpoint 清理配置
    struct StaleEndpointCleanupConfig {
        bool enable_cleanup_after_failover{true};      // 是否在 failover 后启用清理
        std::chrono::milliseconds validation_timeout{500};  // 验证超时时间
        size_t max_concurrent_validations{10};              // 最大并发验证数
        std::chrono::seconds async_delay_after_failover{5}; // failover 后延迟执行时间
    } stale_endpoint_cleanup;
};
```

### 3.4 扩展需求

#### 3.4.1 SegmentManager 接口扩展

需要在 `SegmentManager` 中添加以下接口：

```cpp
class SegmentManager {
public:
    // 获取所有 mounted segments（包括 te_endpoint）
    ErrorCode GetAllMountedSegments(
        std::vector<std::pair<UUID, std::string>>& segments_and_endpoints);

    // 更新 segment 的 te_endpoint
    ErrorCode UpdateSegmentEndpoint(const UUID& segment_id,
                                   const std::string& te_endpoint);
};
```

#### 3.4.2 性能优化

1. **去重**：同一个 endpoint 可能被多个 segment/replica 使用，只需验证一次
2. **缓存**：验证结果可以缓存一段时间，避免重复验证
3. **批量处理**：将清理操作批量执行，减少锁竞争

### 3.5 错误处理和日志

1. **验证失败**：记录详细的错误信息，包括 endpoint、错误类型、错误消息
2. **清理失败**：记录警告日志，但不影响其他清理操作
3. **统计信息**：记录清理的 endpoint 数量、清理耗时等指标

### 3.6 测试策略

1. **单元测试**：
   - `EndpointValidator::ValidateEndpoint` 的各种场景（可达、不可达、超时等）
   - `StaleEndpointCleanupManager` 的收集和清理逻辑

2. **集成测试**：
   - 模拟 HA failover 场景，验证清理机制是否正常工作
   - 验证清理后的 metadata 是否正确更新到 OpLog

3. **性能测试**：
   - 测试大量 endpoint 的并发验证性能
   - 测试清理操作对正常操作的影响

## 4. 实施计划

### Phase 1: 核心功能实现（1-2 周）
1. 实现 `EndpointValidator` 类
2. 实现基本的 endpoint 收集逻辑（replica transport_endpoint）
3. 实现基本的清理逻辑

### Phase 2: 扩展功能（1 周）
1. 扩展 `SegmentManager` 接口，支持 segment te_endpoint 收集和清理
2. 集成到 `RestoreFromStandbySnapshot`
3. 添加配置参数

### Phase 3: 优化和测试（1-2 周）
1. 性能优化（去重、缓存、批量处理）
2. 完善错误处理和日志
3. 单元测试和集成测试

## 5. 风险评估

1. **性能影响**：大量的 endpoint 验证可能影响系统性能
   - **缓解措施**：异步执行、限制并发度、设置合理的超时时间

2. **误清理**：网络临时故障可能导致正常 endpoint 被误清理
   - **缓解措施**：增加重试机制、记录详细日志、提供手动恢复机制

3. **数据一致性**：清理过程中可能有新的操作进行
   - **缓解措施**：使用适当的锁机制、遵循现有的 metadata 更新流程

## 6. 未来改进

1. **定期清理**：不仅在 failover 后，定期检查和清理陈旧的 endpoint
2. **主动健康检查**：定期检查 endpoint 健康状态，及时发现问题
3. **智能重试**：对于验证失败的 endpoint，可以在一段时间后重新验证
4. **监控指标**：添加监控指标，跟踪陈旧 endpoint 的数量和清理频率