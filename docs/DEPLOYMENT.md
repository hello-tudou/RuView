# RuView 部署指南

## 简介

本指南提供了 RuView WiFi 感知平台在各种环境中的详细部署说明，包括开发环境、生产环境、容器化部署和云部署。

## 目录

- [部署概述](#部署概述)
- [环境要求](#环境要求)
- [开发环境部署](#开发环境部署)
- [Docker 部署](#docker-部署)
- [生产环境部署](#生产环境部署)
- [云平台部署](#云平台部署)
- [高可用部署](#高可用部署)
- [监控和维护](#监控和维护)
- [故障排除](#故障排除)

## 部署概述

RuView 支持多种部署方式，根据您的需求选择合适的方案：

| 部署方式 | 适用场景 | 复杂度 |
|---------|---------|--------|
| Docker Compose | 快速评估、小规模部署 | 低 |
| 本地开发 | 开发和测试 | 中 |
| 生产环境单节点 | 中小规模生产 | 中 |
| Kubernetes | 大规模生产、高可用 | 高 |
| 云平台 (AWS/GCP/Azure) | 云端托管 | 中高 |

## 环境要求

### 最低系统要求

- **CPU**: 2 核心
- **内存**: 4 GB RAM
- **存储**: 20 GB 可用空间
- **操作系统**: Ubuntu 20.04+, macOS 11+, Windows 10 (WSL2)

### 推荐系统要求

- **CPU**: 4+ 核心
- **内存**: 8+ GB RAM
- **存储**: 50+ GB SSD
- **操作系统**: Ubuntu 22.04 LTS

### 软件依赖

- **Docker**: 20.10+ (容器化部署)
- **Python**: 3.9+ (本地部署)
- **Node.js**: 16+ (UI 开发)
- **Rust**: 1.85+ (高性能组件)
- **PostgreSQL**: 13+ (可选，数据持久化)
- **Redis**: 6+ (可选，缓存和会话)

## 开发环境部署

### 步骤 1：克隆仓库

```bash
git clone https://github.com/ruvnet/RuView.git
cd RuView
```

### 步骤 2：安装依赖

#### 使用安装脚本

```bash
./install.sh --profile python
```

#### 手动安装 Python 依赖

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -e .
```

### 步骤 3：配置环境

```bash
cp example.env .env
# 编辑 .env 文件，根据需要修改配置
```

关键配置项：

```env
# 服务器配置
HOST=0.0.0.0
PORT=8000
DEBUG=true

# 数据库配置 (可选)
DATABASE_URL=postgresql://user:password@localhost:5432/wifi_densepose

# Redis 配置 (可选)
REDIS_URL=redis://localhost:6379/0

# 硬件配置
WIFI_INTERFACE=wlan0
MOCK_HARDWARE=true  # 开发环境设置为 true
```

### 步骤 4：启动开发服务

```bash
# Python API 服务
cd v1
uvicorn src.api.main:app --reload --host 0.0.0.0 --port 8000
```

### 步骤 5：启动 UI（可选）

```bash
cd ui
python -m http.server 3000
```

访问 http://localhost:3000 查看 UI。

## Docker 部署

### 快速启动

使用 Docker 是最简单的部署方式：

```bash
# 拉取镜像
docker pull ruvnet/wifi-densepose:latest

# 运行容器
docker run -d \
  --name ruview \
  -p 3000:3000 \
  -p 3001:3001 \
  -p 5005:5005/udp \
  -e CSI_SOURCE=simulated \
  ruvnet/wifi-densepose:latest
```

### Docker Compose 部署

使用 Docker Compose 进行完整部署：

1. **创建部署目录**

   ```bash
   mkdir -p /opt/ruview
   cd /opt/ruview
   ```

2. **复制 docker-compose.yml**

   ```bash
   cp /path/to/RuView/docker/docker-compose.yml .
   ```

3. **创建环境变量文件**

   ```bash
   cat > .env << 'EOF'
   CSI_SOURCE=simulated
   RUST_LOG=info
   EOF
   ```

4. **启动服务**

   ```bash
   docker-compose up -d
   ```

5. **查看服务状态**

   ```bash
   docker-compose ps
   docker-compose logs -f
   ```

### 自定义 Docker 构建

```bash
# 构建 Rust 版本
docker build -t ruview:rust -f docker/Dockerfile.rust .

# 构建 Python 版本
docker build -t ruview:python -f docker/Dockerfile.python .

# 运行自定义构建的镜像
docker run -p 3000:3000 ruview:rust
```

## 生产环境部署

### 前置准备

1. **服务器准备**
   - 安装 Ubuntu 22.04 LTS
   - 更新系统：`sudo apt update && sudo apt upgrade -y`
   - 创建专用用户：`sudo useradd -m -s /bin/bash ruview`

2. **安装依赖**

   ```bash
   # 安装基础工具
   sudo apt install -y curl wget git vim htop

   # 安装 Docker
   curl -fsSL https://get.docker.com -o get-docker.sh
   sudo sh get-docker.sh
   sudo usermod -aG docker ruview

   # 安装 Docker Compose
   sudo apt install -y docker-compose-plugin
   ```

3. **配置防火墙**

   ```bash
   sudo ufw allow 22/tcp
   sudo ufw allow 80/tcp
   sudo ufw allow 443/tcp
   sudo ufw allow 3000/tcp
   sudo ufw enable
   ```

### 使用 Docker Compose 生产部署

1. **准备配置文件**

   ```bash
   sudo -u ruview mkdir -p /opt/ruview
   cd /opt/ruview
   sudo -u ruview git clone https://github.com/ruvnet/RuView.git .
   ```

2. **生产环境配置**

   创建生产环境的 `docker-compose.prod.yml`：

   ```yaml
   version: "3.9"

   services:
     sensing-server:
       image: ruvnet/wifi-densepose:latest
       restart: unless-stopped
       ports:
         - "3000:3000"
         - "3001:3001"
         - "5005:5005/udp"
       environment:
         - RUST_LOG=info
         - CSI_SOURCE=esp32
       volumes:
         - ./data:/app/data
         - ./logs:/app/logs
       healthcheck:
         test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
         interval: 30s
         timeout: 10s
         retries: 3
         start_period: 40s

     postgres:
       image: postgres:15-alpine
       restart: unless-stopped
       environment:
         - POSTGRES_USER=ruview
         - POSTGRES_PASSWORD=secure-password
         - POSTGRES_DB=ruview
       volumes:
         - postgres-data:/var/lib/postgresql/data
       healthcheck:
         test: ["CMD-SHELL", "pg_isready -U ruview"]
         interval: 10s
         timeout: 5s
         retries: 5

     redis:
       image: redis:7-alpine
       restart: unless-stopped
       volumes:
         - redis-data:/data
       command: redis-server --appendonly yes
       healthcheck:
         test: ["CMD", "redis-cli", "ping"]
         interval: 10s
         timeout: 3s
         retries: 5

   volumes:
     postgres-data:
     redis-data:
   ```

3. **启动生产服务**

   ```bash
   sudo -u ruview docker-compose -f docker-compose.prod.yml up -d
   ```

4. **配置反向代理 (Nginx)**

   ```bash
   sudo apt install -y nginx

   # 创建 Nginx 配置
   sudo tee /etc/nginx/sites-available/ruview > /dev/null << 'EOF'
   server {
       listen 80;
       server_name your-domain.com;

       client_max_body_size 100M;

       location / {
           proxy_pass http://localhost:3000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
           proxy_cache_bypass $http_upgrade;
       }

       location /ws {
           proxy_pass http://localhost:3001;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection "upgrade";
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
       }
   }
   EOF

   # 启用站点
   sudo ln -s /etc/nginx/sites-available/ruview /etc/nginx/sites-enabled/
   sudo rm -f /etc/nginx/sites-enabled/default

   # 测试并重新加载 Nginx
   sudo nginx -t
   sudo systemctl reload nginx
   ```

5. **配置 SSL (Let's Encrypt)**

   ```bash
   sudo apt install -y certbot python3-certbot-nginx
   sudo certbot --nginx -d your-domain.com
   ```

## 云平台部署

### AWS 部署

#### 使用 EC2 部署

1. **启动 EC2 实例**
   - 实例类型：t3.medium 或更高
   - 操作系统：Ubuntu 22.04 LTS
   - 安全组：开放 22, 80, 443, 3000 端口

2. **按照生产环境部署步骤**进行配置

#### 使用 ECS/Fargate 部署

1. **创建 ECR 仓库**

   ```bash
   aws ecr create-repository --repository-name ruview
   ```

2. **推送镜像到 ECR**

   ```bash
   # 登录 ECR
   aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com

   # 构建并推送
   docker tag ruvnet/wifi-densepose:latest <account-id>.dkr.ecr.us-east-1.amazonaws.com/ruview:latest
   docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/ruview:latest
   ```

3. **创建 ECS 任务定义和服务**

### Google Cloud Platform (GCP) 部署

#### 使用 Compute Engine

1. **创建 VM 实例**

   ```bash
   gcloud compute instances create ruview-server \
     --machine-type=e2-medium \
     --image-family=ubuntu-2204-lts \
     --image-project=ubuntu-os-cloud \
     --tags=http-server,https-server \
     --scopes=cloud-platform
   ```

2. **配置防火墙**

   ```bash
   gcloud compute firewall-rules create allow-ruview \
     --allow=tcp:3000,tcp:3001,udp:5005 \
     --target-tags=ruview-server
   ```

3. **SSH 连接并部署**

   ```bash
   gcloud compute ssh ruview-server
   ```

### Azure 部署

#### 使用 Azure VM

1. **创建 VM**

   ```bash
   az vm create \
     --resource-group ruview-rg \
     --name ruview-server \
     --image Ubuntu2204 \
     --admin-username azureuser \
     --generate-ssh-keys \
     --size Standard_D2s_v3
   ```

2. **开放端口**

   ```bash
   az vm open-port \
     --resource-group ruview-rg \
     --name ruview-server \
     --port 80,443,3000,3001
   ```

## 高可用部署

### Kubernetes 部署

1. **准备 Kubernetes 清单文件**

   创建 `k8s/deployment.yaml`：

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: ruview
     namespace: ruview
   spec:
     replicas: 3
     selector:
       matchLabels:
         app: ruview
     template:
       metadata:
         labels:
           app: ruview
       spec:
         containers:
         - name: ruview
           image: ruvnet/wifi-densepose:latest
           ports:
           - containerPort: 3000
             name: http
           - containerPort: 3001
             name: websocket
           env:
           - name: RUST_LOG
             value: info
           - name: CSI_SOURCE
             value: esp32
           resources:
             requests:
               cpu: "500m"
               memory: "512Mi"
             limits:
               cpu: "2000m"
               memory: "2Gi"
           livenessProbe:
             httpGet:
               path: /health
               port: 3000
             initialDelaySeconds: 30
             periodSeconds: 10
           readinessProbe:
             httpGet:
               path: /ready
               port: 3000
             initialDelaySeconds: 5
             periodSeconds: 5
   ```

2. **部署到 Kubernetes**

   ```bash
   # 创建命名空间
   kubectl create namespace ruview

   # 部署应用
   kubectl apply -f k8s/

   # 检查状态
   kubectl get pods -n ruview
   kubectl get services -n ruview
   ```

## 监控和维护

### 日志管理

1. **配置日志轮转**

   ```bash
   sudo tee /etc/logrotate.d/ruview > /dev/null << 'EOF'
   /opt/ruview/logs/*.log {
       daily
       rotate 14
       compress
       delaycompress
       missingok
       notifempty
       create 0640 ruview ruview
       sharedscripts
       postrotate
           docker-compose -f /opt/ruview/docker-compose.prod.yml restart sensing-server
       endscript
   }
   EOF
   ```

### 监控设置

1. **使用 Prometheus 和 Grafana**

   项目已包含监控配置：

   ```bash
   cd monitoring
   docker-compose up -d
   ```

2. **访问 Grafana**
   - URL: http://localhost:3000
   - 默认用户名: admin
   - 默认密码: admin

### 备份策略

1. **数据库备份**

   ```bash
   # 创建备份脚本
   cat > /opt/ruview/scripts/backup.sh << 'EOF'
   #!/bin/bash
   BACKUP_DIR="/opt/ruview/backups"
   DATE=$(date +%Y%m%d_%H%M%S)
   mkdir -p $BACKUP_DIR

   # 备份 PostgreSQL
   docker exec ruview-postgres-1 pg_dump -U ruview ruview | gzip > $BACKUP_DIR/ruview_db_$DATE.sql.gz

   # 备份数据目录
   tar -czf $BACKUP_DIR/ruview_data_$DATE.tar.gz -C /opt/ruview data

   # 保留 7 天的备份
   find $BACKUP_DIR -type f -mtime +7 -delete
   EOF

   chmod +x /opt/ruview/scripts/backup.sh

   # 添加到 cron
   (crontab -l 2>/dev/null; echo "0 2 * * * /opt/ruview/scripts/backup.sh") | crontab -
   ```

## 故障排除

### 常见问题

#### 1. 容器无法启动

```bash
# 查看日志
docker-compose logs sensing-server

# 检查端口占用
sudo netstat -tulpn | grep -E '3000|3001|5005'
```

#### 2. ESP32 无法连接

```bash
# 检查 UDP 端口
sudo tcpdump -i any udp port 5005

# 验证 ESP32 配置
python firmware/esp32-csi-node/provision.py --port COM9 --verify
```

#### 3. 性能问题

```bash
# 查看资源使用
docker stats

# 增加容器资源限制
# 编辑 docker-compose.yml，添加 resources 配置
```

#### 4. 数据库连接失败

```bash
# 检查 PostgreSQL 容器状态
docker-compose ps postgres

# 查看 PostgreSQL 日志
docker-compose logs postgres

# 测试连接
docker exec -it ruview-postgres-1 psql -U ruview -d ruview
```

### 获取支持

- GitHub Issues: [https://github.com/ruvnet/RuView/issues](https://github.com/ruvnet/RuView/issues)
- 完整文档: [docs/](.)
- 架构决策: [docs/adr/README.md](adr/README.md)

## 更新和升级

### 升级到新版本

```bash
# 拉取最新代码
cd /opt/ruview
sudo -u ruview git pull

# 拉取最新镜像
sudo -u ruview docker-compose pull

# 重启服务
sudo -u ruview docker-compose up -d
```

### 零停机升级

对于 Kubernetes 部署：

```bash
# 更新镜像
kubectl set image deployment/ruview ruview=ruvnet/wifi-densepose:new-version -n ruview

# 监控滚动更新
kubectl rollout status deployment/ruview -n ruview

# 如需要回滚
kubectl rollout undo deployment/ruview -n ruview
```
