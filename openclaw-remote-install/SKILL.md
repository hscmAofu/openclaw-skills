# OpenClaw 远程服务器安装技能

在远程 Linux 服务器上安装和配置 OpenClaw 的完整流程。

## 前置条件

### 本地环境
- OpenClaw 已安装并能正常运行
- 具备 SSH 客户端功能

### 远程服务器要求
- **操作系统**: Linux (OpenCloudOS/CentOS/Ubuntu 等)
- **权限**: root 或具有 sudo 权限的用户
- **网络**: 可访问互联网
- **端口**: 22 (SSH) 默认开放

### 访问方式
优先使用 **SSH 密钥认证**，避免密码泄露：
```bash
# 生成密钥对
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_openclaw

# 复制公钥到服务器
ssh-copy-id -i ~/.ssh/id_ed25519_openclaw.pub root@<服务器IP>
```

## 安装流程

### 步骤 1：建立 SSH 连接

```bash
# 使用密钥连接
ssh -i ~/.ssh/id_ed25519_openclaw root@<服务器IP>

# 或使用密码（不推荐）
ssh root@<服务器IP>
```

### 步骤 2：系统环境准备

```bash
# 更新系统包
yum update -y  # CentOS/OpenCloudOS
apt update && apt upgrade -y  # Ubuntu/Debian

# 安装必要依赖
yum install -y curl wget git  # CentOS/OpenCloudOS
apt install -y curl wget git  # Ubuntu/Debian

# 安装 Node.js (OpenClaw 依赖)
curl -fsSL https://deb.nodesource.com/setup_22.x | bash -
yum install -y nodejs  # 或使用 nvm 安装
```

### 步骤 3：安装 OpenClaw

```bash
# 方式 1：使用 npm/pnpm
npm install -g openclaw
# 或
pnpm add -g openclaw

# 方式 2：从源码安装
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install
pnpm build
pnpm link --global

# 验证安装
openclaw --version
```

### 步骤 4：配置 OpenClaw

```bash
# 初始化配置
openclaw configure

# 或使用环境变量
export OPENCLAW_API_KEY="your-api-key"
export OPENCLAW_GATEWAY_URL="https://gateway.openclaw.ai"
```

### 步骤 5：启动 Gateway 服务

```bash
# 后台启动 Gateway
openclaw gateway start

# 或使用 systemd 服务
cat > /etc/systemd/system/openclaw-gateway.service << 'EOF'
[Unit]
Description=OpenClaw Gateway
After=network.target

[Service]
Type=simple
User=root
ExecStart=/usr/bin/openclaw gateway start
Restart=always

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable openclaw-gateway
systemctl start openclaw-gateway
```

## 安全与维护

### 安全加固

```bash
# 修改 SSH 默认端口（可选）
sed -i 's/#Port 22/Port 2222/' /etc/ssh/sshd_config

# 禁用 root 密码登录
sed -i 's/#PermitRootLogin yes/PermitRootLogin prohibit-password/' /etc/ssh/sshd_config

# 重启 SSH
systemctl restart sshd
```

### 清理工作

```bash
# 清除敏感环境变量
unset APP_ID APP_SECRET TENANT_TOKEN

# 删除临时凭证文件
rm -f /tmp/feishu_creds.txt

# 清理命令历史
history -c
```

## 故障排查

| 问题 | 原因 | 解决 |
|------|------|------|
| SSH 连接失败 | 密钥权限或网络问题 | 检查 `~/.ssh` 权限为 700，确认端口开放 |
| Node 安装失败 | 系统不兼容 | 使用 nvm 安装指定版本 |
| OpenClaw 启动失败 | 依赖缺失 | 检查 `openclaw doctor` 输出 |
| Gateway 无法访问 | 防火墙或绑定地址 | 检查 `0.0.0.0:8080` 是否监听 |

## 参考资料

- [OpenClaw 官方文档](https://docs.openclaw.ai)
- [飞书开放平台](https://open.feishu.cn/)
- [Node.js 官方安装指南](https://nodejs.org/en/download)
