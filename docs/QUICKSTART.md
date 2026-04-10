# RuView 快速入门指南

## 简介

RuView 是一个 WiFi 感知平台，可以将普通 WiFi 信号转化为空间智能。通过 WiFi 信号检测人员、测量呼吸和心率、追踪动作以及监控房间 —— 穿透墙壁、在黑暗中、无需摄像头或可穿戴设备。只需物理信号。

## 目录

- [前置条件](#前置条件)
- [快速开始](#快速开始)
  - [方案一：Docker 部署（无需硬件）](#方案一docker-部署无需硬件)
  - [方案二：硬件 + 软件](#方案二硬件--软件)
  - [方案三：从源码安装](#方案三从源码安装)
- [硬件配置](#硬件配置)
- [首次使用](#首次使用)
- [下一步](#下一步)

## 前置条件

### 软件要求

- **操作系统**: macOS, Linux, 或 Windows (WSL2)
- **Docker**: 20.10+ (推荐)
- **Python**: 3.9+ (如果从源码安装)
- **Rust**: 1.85+ (可选，用于高性能部署)

### 硬件要求（可选）

- **ESP32-S3**: ~$9 用于完整的 CSI 数据采集
- **Cognitum Seed**: 可选，用于持久化存储和 AI 集成

## 快速开始

### 方案一：Docker 部署（无需硬件）

这是最快的入门方式，不需要任何特殊硬件。

1. **拉取 Docker 镜像**

   ```bash
   docker pull ruvnet/wifi-densepose:latest
   ```

2. **运行容器**

   ```bash
   docker run -p 3000:3000 ruvnet/wifi-densepose:latest
   ```

3. **打开浏览器访问**

   访问 [http://localhost:3000](http://localhost:3000) 查看演示界面。

### 方案二：硬件 + 软件

使用 ESP32-S3 硬件进行实时感知。

#### 硬件准备

1. 获取 ESP32-S3 开发板
2. 安装必要的工具链

#### 软件安装

1. **克隆仓库**

   ```bash
   git clone https://github.com/ruvnet/RuView.git
   cd RuView
   ```

2. **烧录固件到 ESP32-S3**

   ```bash
   python -m esptool --chip esp32s3 --port COM9 --baud 460800 \
     write_flash 0x0 bootloader.bin 0x8000 partition-table.bin \
     0xf000 ota_data_initial.bin 0x20000 esp32-csi-node.bin
   ```

   （替换 `COM9` 为你的串口）

3. **配置 WiFi**

   ```bash
   python firmware/esp32-csi-node/provision.py --port COM9 \
     --ssid "YourWiFi" --password "secret" --target-ip 192.168.1.20
   ```

4. **启动感知服务**

   ```bash
   cd docker
   docker-compose up
   ```

5. **访问界面**

   打开浏览器访问 [http://localhost:3000](http://localhost:3000)

### 方案三：从源码安装

#### 步骤 1：系统检测

```bash
./install.sh --check-only
```

#### 步骤 2：交互式安装

```bash
./install.sh
```

安装脚本会提供多个配置文件（profiles）供选择：

- `verify`: 仅用于验证（最小化安装）
- `python`: 完整的 Python 管道（API 服务、感知、分析）
- `rust`: Rust 管道（高性能，约 810 倍速度提升）
- `browser`: 浏览器部署（WASM）
- `docker`: Docker 部署
- `iot`: ESP32 传感器网格 + 聚合器
- `field`: WiFi-Mat 灾难响应部署
- `full`: 安装所有可用组件

#### 步骤 3：验证安装

```bash
./verify
```

## 硬件配置

### 推荐硬件配置

| 方案 | 硬件 | 成本 | 功能 |
|------|------|------|------|
| 入门 | 1x ESP32-S3 | ~$9 | 基础 CSI 数据采集 |
| 推荐 | 3-6x ESP32-S3 + WiFi 路由器 | ~$54 | 多节点，完整功能 |
| 高级 | ESP32-S3 + Cognitum Seed | ~$140 | 持久化存储、kNN、见证链 |

### ESP32-S3 配置

1. **连接硬件**
   - 将 ESP32-S3 通过 USB 连接到电脑

2. **配置固件**
   - 编辑 [firmware/esp32-csi-node/sdkconfig.defaults](firmware/esp32-csi-node/sdkconfig.defaults)
   - 设置 WiFi SSID 和密码
   - 配置目标 IP 地址

3. **构建和烧录**
   ```bash
   cd firmware/esp32-csi-node
   idf.py set-target esp32s3
   idf.py build
   idf.py flash monitor
   ```

## 首次使用

### 1. 验证系统

确保所有组件正常运行：

```bash
# 运行管道验证
./verify
```

### 2. 启动感知服务

使用 Docker Compose：

```bash
cd docker
docker-compose up -d
```

或直接启动：

```bash
# Python 版本
cd v1
uvicorn src.api.main:app --host 0.0.0.0 --port 8000

# Rust 版本
cd rust-port/wifi-densepose-rs
cargo run --release --package wifi-densepose-api
```

### 3. 访问界面

打开浏览器访问：
- 主界面：[http://localhost:3000](http://localhost:3000)
- API 文档：[http://localhost:8000/docs](http://localhost:8000/docs)
- 实时演示：[https://ruvnet.github.io/RuView/](https://ruvnet.github.io/RuView/)

### 4. 运行示例

#### 环境监控示例

```bash
python examples/environment/room_monitor.py
```

#### 医疗健康示例

```bash
python examples/medical/vitals_suite.py
```

#### 压力监控示例

```bash
python examples/stress/hrv_stress_monitor.py
```

## 下一步

- 查看 [完整用户指南](user-guide.md) 了解详细功能
- 阅读 [架构决策记录](adr/README.md) 了解技术选择
- 查看 [示例目录](../examples/) 尝试更多应用
- 阅读 [部署指南](DEPLOYMENT.md) 了解生产环境部署

## 获取帮助

- GitHub Issues: [https://github.com/ruvnet/RuView/issues](https://github.com/ruvnet/RuView/issues)
- 完整文档：[docs/](.)
- 项目主页：[https://github.com/ruvnet/RuView](https://github.com/ruvnet/RuView)
