# Client PUT Test 使用说明

## 概述

`client_put_test` 是一个简单的测试工具，用于测试 Mooncake Client 的基本 PUT 功能。它会每秒执行一次 PUT 操作，key 和 value 都是随机生成的。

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
  --put_interval_sec=1 \
  --max_operations=100
```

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
| `--put_interval_sec` | int32 | `1` | PUT 操作之间的间隔（秒） |
| `--max_operations` | int32 | `0` | 最大 PUT 操作次数（0 = 无限制） |

## 使用场景

### 1. 基本功能测试（每秒 PUT 一次，持续 60 次）

```bash
./client_put_test \
  --metadata_server=http://127.0.0.1:8080/metadata \
  --master_server_entry=127.0.0.1:50051 \
  --max_operations=60
```

### 2. 大 value 测试（10KB value，每 2 秒一次）

```bash
./client_put_test \
  --metadata_server=http://127.0.0.1:8080/metadata \
  --master_server_entry=127.0.0.1:50051 \
  --value_size=10240 \
  --put_interval_sec=2
```

### 3. 使用 RDMA 协议

```bash
./client_put_test \
  --metadata_server=http://127.0.0.1:8080/metadata \
  --master_server_entry=127.0.0.1:50051 \
  --protocol=rdma \
  --device_name=mlx5_0
```

### 4. 快速测试（每 0.5 秒一次，100 次后停止）

```bash
./client_put_test \
  --metadata_server=http://127.0.0.1:8080/metadata \
  --master_server_entry=127.0.0.1:50051 \
  --put_interval_sec=0 \
  --max_operations=100
```

注意：`--put_interval_sec=0` 会立即执行，不等待。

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
I0112 12:00:00.345678 12345 client_put_test.cpp:63] Starting PUT test: interval=1s, value_size=1024 bytes, max_operations=unlimited
I0112 12:00:00.456789 12345 client_put_test.cpp:89] [PUT #1] SUCCESS: key=test_key_123456, value_size=1024, elapsed=100ms
I0112 12:00:01.567890 12345 client_put_test.cpp:89] [PUT #2] SUCCESS: key=test_key_789012, value_size=1024, elapsed=1100ms
I0112 12:00:02.678901 12345 client_put_test.cpp:89] [PUT #3] SUCCESS: key=test_key_345678, value_size=1024, elapsed=2100ms
...
```

## Key 和 Value 生成规则

- **Key**: `test_key_<随机6位数字>`，例如 `test_key_123456`
- **Value**: 随机生成的字母数字字符串，长度为 `--value_size` 指定的字节数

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

