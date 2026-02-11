## 概述

`client_put_test` 是一个模拟真实推理场景的测试工具，用于测试 Mooncake Client 的 GET/PUT 功能。它模拟典型的缓存使用模式：

1. **先 GET 查询**：每次请求时，先从缓存中查询 key
2. **命中则跳过 PUT**：如果 GET 命中（key 存在），则不需要 PUT
3. **未命中则 PUT**：如果 GET 未命中（key 不存在），则执行 PUT 操作
4. **命中率逐渐提高**：随着写入的 key 越来越多，GET 命中率会逐渐提高

这种模式模拟了真实推理场景：随着数据积累，缓存命中率会逐渐提高，减少不必要的 PUT 操作。

## 编译

```bash
cd build
cmake .. -DSTORE_USE_ETCD=ON
make client_put_test
```

或者使用完整的构建命令：

```bash
cd build
cmake .. -DSTORE_USE_ETCD=ON -DCMAKE_BUILD_TYPE=Release
make -j$(nproc) client_put_test
```

编译后的可执行文件位于：`build/mooncake-store/tests/e2e/client_put_test`

## 使用方法

### 基本用法（使用默认参数）

```bash
./client_put_test
```

### 完整参数示例

```bash
./client_put_test \
  --hostname=localhost:9001 \
  --metadata_server=http://127.0.0.1:8080/metadata \
  --master_server_entry=127.0.0.1:50051 \
  --protocol=tcp \
  --segment_size_mb=128 \
  --value_size=1024 \
  --operation_interval_microsec=10000 \
  --max_operations=1000 \
  --key_space_size=10000
```

### 自动连接新主的命令示例：
```
./client_put_test \
  --hostname=localhost:9001 \
  --metadata_server=http://127.0.0.1:8080/metadata \
  --master_server_entry="etcd://127.0.0.1:2379?cluster_id=mooncake_cluster" \
  --protocol=tcp \
  --segment_size_mb=128 \
  --value_size=1024 \
  --operation_interval_microsec=1000000 \
  --max_operations=1000 \
  --key_space_size=10000
```
本地环境的cluster_id一般为：12617104576396644977

## 命令行参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `--hostname` | string | `localhost:9001` | Client 的本地主机名（IP:Port） |
| `--metadata_server` | string | `http://127.0.0.1:8080/metadata` | Transfer Engine 元数据服务器连接字符串 |
| `--master_server_entry` | string | `127.0.0.1:50051` | Master 服务器地址（IP:Port） |
| `--protocol` | string | `tcp` | 传输协议：`tcp` 或 `rdma` |
| `--device_name` | string | `""` | RDMA 设备名称（protocol=rdma 时使用） |
| `--segment_size_mb` | int32 | `128` | 挂载的段大小（MB） |
| `--value_size` | int32 | `1024` | 每次 PUT 的 value 大小（字节） |
| `--operation_interval_sec` | int32 | `1` | 每次操作（GET+PUT）之间的间隔（秒） |
| `--max_operations` | int32 | `0` | 最大操作次数（0 = 无限制） |
| `--key_space_size` | int32 | `1000` | Key 空间大小（唯一 key 的数量）。**较小的值会导致更高的命中率**，因为随着写入的 key 增多，重复查询已存在的 key 的概率增加 |
| `--stats_report_interval` | int32 | `10` | 每 N 次操作后报告统计信息（0 = 禁用定期报告） |

## 使用场景

### 1. 基本推理场景模拟（默认配置）

```bash
./client_put_test \
  --metadata_server=http://127.0.0.1:8080/metadata \
  --master_server_entry=127.0.0.1:50051
```

- 每秒执行一次 GET+PUT 操作
- Key 空间：1000 个唯一 key
- 随着写入的 key 增多，GET 命中率会逐渐提高

### 2. 高命中率场景（小 key 空间）

```bash
./client_put_test \
  --metadata_server=http://127.0.0.1:8080/metadata \
  --master_server_entry=127.0.0.1:50051 \
  --key_space_size=100 \
  --max_operations=200
```

- Key 空间只有 100 个，命中率会快速提高
- 适合测试高命中率场景

### 3. 低命中率场景（大 key 空间）

```bash
./client_put_test \
  --metadata_server=http://127.0.0.1:8080/metadata \
  --master_server_entry=127.0.0.1:50051 \
  --key_space_size=10000 \
  --max_operations=500
```

- Key 空间有 10000 个，命中率提高较慢
- 适合测试低命中率场景

### 4. 大 value 测试（10KB value）

```bash
./client_put_test \
  --metadata_server=http://127.0.0.1:8080/metadata \
  --master_server_entry=127.0.0.1:50051 \
  --value_size=10240 \
  --operation_interval_sec=2
```

### 5. 使用 RDMA 协议

```bash
./client_put_test \
  --metadata_server=http://127.0.0.1:8080/metadata \
  --master_server_entry=127.0.0.1:50051 \
  --protocol=rdma \
  --device_name=mlx5_0
```

### 6. 详细统计报告（每 5 次操作报告一次）

```bash
./client_put_test \
  --metadata_server=http://127.0.0.1:8080/metadata \
  --master_server_entry=127.0.0.1:50051 \
  --stats_report_interval=5 \
  --max_operations=50
```

## 前置条件

1. **启动 Master 服务**（启用 HTTP metadata server）：

```bash
./mooncake_master \
  --enable_http_metadata_server=true \
  --http_metadata_server_port=8080 \
  --rpc_port=50051 \
  --rpc_address=0.0.0.0
```

2. **确保 Master 有可用的段**：Master 需要配置足够的存储段供 Client 挂载。

## 输出示例

```
I0112 12:00:00.123456 12345 client_put_test.cpp:44] Successfully created client wrapper
I0112 12:00:00.234567 12345 client_put_test.cpp:57] Successfully mounted segment: size=134217728 bytes (128 MB)
I0112 12:00:00.345678 12345 client_put_test.cpp:75] Starting inference simulation test:
I0112 12:00:00.345679 12345 client_put_test.cpp:76]   Operation interval: 1s
I0112 12:00:00.345680 12345 client_put_test.cpp:77]   Value size: 1024 bytes
I0112 12:00:00.345681 12345 client_put_test.cpp:78]   Key space size: 1000 (smaller = higher hit rate as data accumulates)
I0112 12:00:00.345682 12345 client_put_test.cpp:79]   Max operations: unlimited
I0112 12:00:00.345683 12345 client_put_test.cpp:80]   Stats report interval: 10
I0112 12:00:01.456789 12345 client_put_test.cpp:131] [REQUEST #1] GET MISS -> PUT SUCCESS: key=test_key_123, value_size=1024
I0112 12:00:02.567890 12345 client_put_test.cpp:131] [REQUEST #2] GET MISS -> PUT SUCCESS: key=test_key_456, value_size=1024
I0112 12:00:03.678901 12345 client_put_test.cpp:112] [REQUEST #3] GET HIT: key=test_key_123, value_size=1024
I0112 12:00:10.789012 12345 client_put_test.cpp:171] ========================================
I0112 12:00:10.789013 12345 client_put_test.cpp:172] Statistics (after 10 requests, 10s elapsed):
I0112 12:00:10.789014 12345 client_put_test.cpp:173]   Total requests: 10
I0112 12:00:10.789015 12345 client_put_test.cpp:174]   GET hits: 3 (30.00%)
I0112 12:00:10.789016 12345 client_put_test.cpp:175]   GET misses: 7
I0112 12:00:10.789017 12345 client_put_test.cpp:176]   PUT attempts: 7
I0112 12:00:10.789018 12345 client_put_test.cpp:177]   PUT success: 7 (100.00%)
I0112 12:00:10.789019 12345 client_put_test.cpp:178]   PUT failures: 0
I0112 12:00:10.789020 12345 client_put_test.cpp:179]   Unique keys written: ~7 (out of 1000 key space)
I0112 12:00:10.789021 12345 client_put_test.cpp:180] ========================================
...
```

## Key 和 Value 生成规则

- **Key**: `test_key_<0 到 key_space_size-1>`，例如 `test_key_0`, `test_key_1`, ..., `test_key_999`（当 `key_space_size=1000` 时）
- **Value**: 随机生成的字母数字字符串，长度为 `--value_size` 指定的字节数

## 命中率说明

随着测试的进行，GET 命中率会逐渐提高：

1. **初始阶段**：所有 key 都不存在，GET 全部未命中，需要 PUT
2. **积累阶段**：随着 PUT 操作增多，已存在的 key 增多，GET 命中率逐渐提高
3. **稳定阶段**：当大部分 key 都已写入后，GET 命中率趋于稳定

**Key 空间大小的影响**：
- **小 key 空间**（如 100）：命中率快速提高，适合测试高命中率场景
- **大 key 空间**（如 10000）：命中率提高较慢，适合测试低命中率场景

## 注意事项

1. 确保 Master 服务正在运行且可访问
2. 确保 HTTP metadata server 已启动（如果使用 HTTP 模式）
3. 确保有足够的段空间供 Client 挂载
4. 如果使用 RDMA，确保设备名称正确
5. 程序会持续运行直到达到 `--max_operations` 限制（如果设置）或手动中断（Ctrl+C）

## 故障排查

### 错误：Failed to create client wrapper
- 检查 `--metadata_server` 是否正确
- 检查 `--master_server_entry` 是否正确
- 确保 Master 服务正在运行

### 错误：Failed to mount segment
- 检查 Master 是否有可用的段
- 检查 `--segment_size_mb` 是否合理（不要超过 Master 配置的段大小）

### 错误：PUT FAILED with NO_AVAILABLE_HANDLE
- Master 的段可能已满或被其他 Client 占用
- 尝试减小 `--segment_size_mb` 或增加 Master 的段配置

### 命中率一直很低
- 检查 `--key_space_size` 是否设置过大
- 如果 key 空间太大，命中率提高会很慢
- 尝试减小 `--key_space_size` 来观察命中率变化

