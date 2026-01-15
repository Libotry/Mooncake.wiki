## ✅ Phase 1: 核心功能实现（已完成）

- [x] 实现 `EndpointValidator` 类（头文件和实现）
- [x] 实现基本的 endpoint 收集逻辑（replica transport_endpoint）
- [x] 实现基本的清理逻辑
- [x] 在 `master_service` 中集成清理功能
- [x] 实现 segment te_endpoint 的收集和清理（已提前完成）

## 🔄 Phase 2: 扩展功能（部分完成）

### 已完成
- [x] segment te_endpoint 收集和清理（已实现）
- [x] 集成到 `RestoreFromStandbySnapshot`（已实现）

### 未完成
- [ ] **添加配置参数到 `MasterServiceConfig`**
  - 需要在 `MasterServiceConfig` 中添加 `StaleEndpointCleanupConfig` 结构
  - 需要在 `MasterServiceSupervisorConfig` 中添加对应的配置项
  - 需要在 `master.cpp` 中添加命令行参数（可选）
  - 需要从配置中读取参数并传递给 `StaleEndpointCleanupManager`

## ⏳ Phase 3: 优化和测试（未完成）

### 性能优化
- [x] **去重**：已实现（在 `ValidateEndpointsBatch` 中通过 `endpoint_map` 去重）
- [ ] **缓存**：验证结果可以缓存一段时间，避免重复验证
  - 需要添加缓存机制（例如：`std::unordered_map<std::string, std::pair<ValidationResult, std::chrono::steady_clock::time_point>>`）
  - 需要设置缓存过期时间（例如：5分钟）
  - 需要在验证前检查缓存
- [ ] **批量处理**：将清理操作批量执行，减少锁竞争
  - 当前是逐个清理，可以改为批量收集需要清理的 endpoint，然后批量执行

### 错误处理和日志
- [x] 验证失败：记录详细的错误信息
- [x] 清理失败：记录警告日志
- [x] 统计信息：记录清理的 endpoint 数量
- [ ] **重试机制**：对于验证失败的 endpoint，可以在一段时间后重新验证
  - 需要添加重试队列
  - 需要设置重试间隔和最大重试次数

### 测试
- [ ] **单元测试**
  - [ ] `EndpointValidator::ValidateEndpoint` 的各种场景测试
    - 可达的 endpoint
    - 不可达的 endpoint（Connection refused）
    - 超时的 endpoint
    - 无效格式的 endpoint
  - [ ] `EndpointValidator::ValidateEndpointsBatch` 并发测试
  - [ ] `StaleEndpointCleanupManager::CollectEndpointsToValidate` 测试
  - [ ] `StaleEndpointCleanupManager::CleanupStaleReplicaEndpoint` 测试
  - [ ] `StaleEndpointCleanupManager::CleanupStaleSegmentEndpoint` 测试
- [ ] **集成测试**
  - [ ] 模拟 HA failover 场景
  - [ ] 验证清理机制是否正常工作
  - [ ] 验证清理后的 metadata 是否正确更新到 OpLog
  - [ ] 验证清理后系统是否正常工作
- [ ] **性能测试**
  - [ ] 测试大量 endpoint 的并发验证性能
  - [ ] 测试清理操作对正常操作的影响
  - [ ] 测试缓存机制的效果

## 📋 其他改进项（设计文档中的"未来改进"）

- [ ] **定期清理**：不仅在 failover 后，定期检查和清理陈旧的 endpoint
  - 需要添加定时任务（例如：每小时执行一次）
  - 需要配置清理间隔
- [ ] **主动健康检查**：定期检查 endpoint 健康状态，及时发现问题
  - 需要添加健康检查线程
  - 需要配置检查间隔
- [ ] **智能重试**：对于验证失败的 endpoint，可以在一段时间后重新验证
  - 需要添加重试队列和重试逻辑
- [ ] **监控指标**：添加监控指标，跟踪陈旧 endpoint 的数量和清理频率
  - 需要添加到 `MasterMetricManager` 或 `HAMetricManager`
  - 指标包括：
    - 验证的 endpoint 总数
    - 陈旧的 endpoint 数量
    - 清理的 endpoint 数量
    - 验证耗时
    - 清理耗时

## 🎯 优先级建议

### 高优先级（建议尽快完成）
1. **添加配置参数**（Phase 2）
   - 影响：用户无法自定义清理行为
   - 工作量：小（1-2小时）

2. **单元测试**（Phase 3）
   - 影响：代码质量、回归测试
   - 工作量：中（1-2天）

### 中优先级（建议在下一个版本完成）
3. **缓存机制**（Phase 3）
   - 影响：性能优化
   - 工作量：中（半天）

4. **集成测试**（Phase 3）
   - 影响：功能验证
   - 工作量：中（1-2天）

### 低优先级（可以后续迭代）
5. **定期清理**（未来改进）
   - 影响：长期稳定性
   - 工作量：中（1天）

6. **监控指标**（未来改进）
   - 影响：可观测性
   - 工作量：小（半天）

7. **智能重试**（未来改进）
   - 影响：容错性
   - 工作量：中（1天）

## 📝 当前实现状态总结

### 已完成的核心功能
- ✅ Endpoint 验证（TCP 连接测试）
- ✅ 并发验证多个 endpoints
- ✅ Replica transport_endpoint 收集和清理
- ✅ Segment te_endpoint 收集和清理
- ✅ 异步执行，不阻塞 failover
- ✅ OpLog 同步（通过 `RemoveReplicaByIndex` 和 `ClearInvalidHandles`）

### 代码质量
- ✅ 代码格式符合项目规范（4空格缩进，public/private 缩进3空格）
- ✅ 错误处理和日志记录完善
- ✅ 通过编译检查

### 待改进
- ⚠️ 配置参数硬编码（需要从配置读取）
- ⚠️ 缺少单元测试和集成测试
- ⚠️ 缺少性能优化（缓存、批量处理）
- ⚠️ 缺少监控指标
