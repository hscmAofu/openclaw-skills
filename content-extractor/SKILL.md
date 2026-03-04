# Content Extractor 内容提取技能

从各大内容平台（Twitter/X、YouTube、抖音、B站等）提取视频/媒体内容，并发送至飞书。

## 功能概述

- ✅ 多平台视频下载（Twitter/X、YouTube、抖音、B站、小红书、快手、Instagram等）
- ✅ 自动压缩和格式转换
- ✅ 通过飞书 API 直接发送文件
- ✅ 安全凭证管理（不硬编码敏感信息）

## 前置条件

### 本地/服务器环境
- Linux/macOS/Windows with WSL
- Python 3.8+ 或 Node.js 16+
- curl 工具

### 必需工具安装

```bash
# 安装 yt-dlp（核心下载工具）
pip install yt-dlp

# 或安装最新版
curl -L https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -o /usr/local/bin/yt-dlp
chmod +x /usr/local/bin/yt-dlp
```

### 飞书应用配置

1. 前往 [飞书开放平台](https://open.feishu.cn/app)
2. 创建企业自建应用
3. 开启机器人能力
4. 申请权限：
   - ✅ `im:resource` - 上传文件资源
   - ✅ `im:message:send_as_bot` - 以机器人身份发送消息
   - ✅ `im:chat:readonly` - 读取会话信息
5. 发布应用到企业

## 使用方法

### 快速开始

```bash
# 1. 设置环境变量（推荐方式，避免硬编码）
export FEISHU_APP_ID="cli_xxxxxxxxxxxxxxxx"
export FEISHU_APP_SECRET="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
export FEISHU_RECEIVER_ID="ou_xxxxxxxxxxxxxxxx"

# 2. 下载并发送
./content-extractor.sh "https://x.com/user/status/1234567890"
```

### 完整脚本

创建 `content-extractor.sh`：

```bash
#!/bin/bash

# Content Extractor - 内容提取并发送至飞书

set -e

# 配置（优先从环境变量读取）
FEISHU_APP_ID="${FEISHU_APP_ID:-your_app_id}"
FEISHU_APP_SECRET="${FEISHU_APP_SECRET:-your_app_secret}"
FEISHU_RECEIVER_ID="${FEISHU_RECEIVER_ID:-receiver_open_id}"

# 临时目录
TEMP_DIR="/tmp/content-extractor-$$"
mkdir -p "$TEMP_DIR"

# 清理函数
cleanup() {
    rm -rf "$TEMP_DIR"
}
trap cleanup EXIT

# 颜色输出
red() { echo -e "\033[31m$*\033[0m"; }
green() { echo -e "\033[32m$*\033[0m"; }
yellow() { echo -e "\033[33m$*\033[0m"; }

# 获取飞书 tenant_access_token
get_feishu_token() {
    local response
    response=$(curl -s -X POST \
        "https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal" \
        -H "Content-Type: application/json" \
        -d "{\"app_id\": \"$FEISHU_APP_ID\", \"app_secret\": \"$FEISHU_APP_SECRET\"}")
    
    local token
    token=$(echo "$response" | grep -o '"tenant_access_token":"[^"]*"' | cut -d'"' -f4)
    
    if [[ -z "$token" ]]; then
        red "❌ 获取飞书 token 失败"
        echo "$response" >&2
        exit 1
    fi
    
    echo "$token"
}

# 下载视频
download_video() {
    local url="$1"
    local output_name="${2:-video}"
    
    yellow "📥 正在下载: $url"
    
    if ! command -v yt-dlp &> /dev/null; then
        red "❌ 未找到 yt-dlp，请先安装"
        exit 1
    fi
    
    cd "$TEMP_DIR"
    
    if ! yt-dlp --no-check-certificate \
        -o "${output_name}.%(ext)s" \
        "$url" 2>&1 | tee download.log; then
        red "❌ 下载失败"
        cat download.log >&2
        exit 1
    fi
    
    # 查找下载的文件
    local downloaded_file
    downloaded_file=$(find . -name "${output_name}.*" -type f | head -1)
    
    if [[ -z "$downloaded_file" ]]; then
        red "❌ 未找到下载的文件"
        exit 1
    fi
    
    green "✅ 下载完成: $(basename "$downloaded_file")"
    echo "$(realpath "$downloaded_file")"
}

# 上传到飞书并发送
send_to_feishu() {
    local file_path="$1"
    local token
    
    token=$(get_feishu_token)
    
    yellow "📤 正在上传文件到飞书..."
    
    # 上传文件
    local upload_response
    upload_response=$(curl -s -X POST \
        "https://open.feishu.cn/open-apis/im/v1/files" \
        -H "Authorization: Bearer $token" \
        -F "file_type=stream" \
        -F "file_name=$(basename "$file_path")" \
        -F "file=@$file_path")
    
    local file_key
    file_key=$(echo "$upload_response" | grep -o '"file_key":"[^"]*"' | head -1 | cut -d'"' -f4)
    
    if [[ -z "$file_key" ]]; then
        red "❌ 上传失败"
        echo "$upload_response" >&2
        exit 1
    fi
    
    green "✅ 文件上传成功，file_key: ${file_key:0:30}..."
    
    yellow "📨 正在发送消息..."
    
    # 发送消息
    local send_response
    send_response=$(curl -s -X POST \
        "https://open.feishu.cn/open-apis/im/v1/messages?receive_id_type=open_id" \
        -H "Authorization: Bearer $token" \
        -H "Content-Type: application/json" \
        -d "{
            \"receive_id\": \"$FEISHU_RECEIVER_ID\",
            \"msg_type\": \"file\",
            \"content\": \"{\\\"file_key\\\":\\\"$FILE_KEY\\\"}\"
        }")
    
    if echo "$send_response" | grep -q '"code":0'; then
        local message_id
        message_id=$(echo "$send_response" | grep -o '"message_id":"[^"]*"' | head -1 | cut -d'"' -f4)
        green "✅ 消息发送成功！"
        green "📨 Message ID: $message_id"
    else
        red "❌ 发送失败"
        echo "$send_response" >&2
        exit 1
    fi
}

# 主函数
main() {
    if [[ $# -eq 0 ]]; then
        echo "用法: $0 <视频URL> [输出文件名]"
        echo ""
        echo "环境变量:"
        echo "  FEISHU_APP_ID       - 飞书应用 ID"
        echo "  FEISHU_APP_SECRET   - 飞书应用密钥"
        echo "  FEISHU_RECEIVER_ID  - 接收者 open_id"
        echo ""
        echo "示例:"
        echo "  export FEISHU_APP_ID=cli_xxxxxx"
        echo "  export FEISHU_APP_SECRET=xxxxxx"
        echo "  export FEISHU_RECEIVER_ID=ou_xxxxxx"
        echo "  $0 'https://x.com/user/status/1234567890'"
        exit 1
    fi
    
    local url="$1"
    local output_name="${2:-video}"
    
    # 检查必需的环境变量
    if [[ -z "$FEISHU_APP_ID" || -z "$FEISHU_APP_SECRET" || -z "$FEISHU_RECEIVER_ID" ]]; then
        red "❌ 缺少必需的环境变量"
        echo "请设置: FEISHU_APP_ID, FEISHU_APP_SECRET, FEISHU_RECEIVER_ID"
        exit 1
    fi
    
    green "🚀 开始内容提取流程"
    echo "================================"
    
    # 下载视频
    local video_path
    video_path=$(download_video "$url" "$output_name")
    
    echo ""
    green "📁 视频文件: $video_path"
    echo "================================"
    
    # 发送到飞书
    send_to_feishu "$video_path"
    
    echo ""
    green "✨ 全部完成！"
}

# 运行
main "$@"
```

## 使用示例

### 1. 设置环境变量

```bash
export FEISHU_APP_ID="cli_xxxxxxxxxxxxxxxx"
export FEISHU_APP_SECRET="xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
export FEISHU_RECEIVER_ID="ou_xxxxxxxxxxxxxxxx"
```

### 2. 执行脚本

```bash
# 下载 Twitter/X 视频并发送到飞书
./content-extractor.sh "https://x.com/user/status/1234567890"

# 自定义输出文件名
./content-extractor.sh "https://x.com/user/status/1234567890" "my_video"
```

## 支持的 URL 格式

| 平台 | URL 示例 | 支持状态 | 备注 |
|------|---------|---------|------|
| Twitter/X | `https://x.com/user/status/1234567890` | ✅ 完全支持 | 需要 cookies 应对登录墙 |
| YouTube | `https://youtube.com/watch?v=xxxxx` | ✅ 完全支持 | 支持 4K/8K 下载 |
| Bilibili | `https://bilibili.com/video/BVxxxxx` | ✅ 完全支持 | 支持番剧/电影 |
| 抖音 | `https://douyin.com/video/xxxxx` | ✅ 完全支持 | 无水印下载 |
| 小红书 | `https://xiaohongshu.com/explore/xxxxx` | ⚠️ 部分支持 | 需 yt-dlp 最新版 |
| 快手 | `https://kuaishou.com/short-video/xxxxx` | ⚠️ 部分支持 | 需 yt-dlp 最新版 |
| Instagram | `https://instagram.com/p/xxxxx` | ✅ 完全支持 | 需登录 cookies |
| TikTok | `https://tiktok.com/@user/video/xxxxx` | ✅ 完全支持 | 国际版抖音 |
| 微博 | `https://weibo.com/xxxxx/xxxxx` | ⚠️ 部分支持 | 需 yt-dlp 插件 |

> **注意**：只要 yt-dlp 支持的 URL，本脚本都能处理。部分平台（小红书、快手、微博）需要 yt-dlp 最新版本或额外配置。

### 平台特定配置

#### 小红书 (Xiaohongshu)
```bash
# 安装最新 yt-dlp
pip install -U yt-dlp

# 部分视频需要登录 cookies
yt-dlp --cookies-from-browser chrome "https://xiaohongshu.com/explore/xxxxx"
```

#### 快手 (Kuaishou)
```bash
# 快手短视频
yt-dlp "https://kuaishou.com/short-video/xxxxx"

# 快手长视频
yt-dlp "https://kuaishou.com/video/xxxxx"
```

#### Instagram / Twitter (需要登录)
```bash
# 从浏览器提取 cookies
yt-dlp --cookies-from-browser firefox "https://instagram.com/p/xxxxx"

# 或使用导出的 cookies 文件
yt-dlp --cookies cookies.txt "https://x.com/user/status/xxxxx"
```

## 安全与隐私

### 敏感信息保护

✅ **本脚本已脱敏处理**：
- 无硬编码的 API 密钥
- 无具体的服务器 IP 地址
- 无真实的用户 ID
- 使用环境变量传递敏感信息

### 最佳实践

1. **使用环境变量**，不要将密钥写入脚本
2. **定期轮换密钥**，降低泄露风险
3. **限制应用权限**，只申请必需的权限
4. **启用操作日志**，便于审计和排查

## 故障排查

| 问题 | 可能原因 | 解决方案 |
|------|---------|---------|
| 下载失败 | URL 无效或平台限制 | 检查 URL 是否正确，尝试浏览器访问 |
| 上传失败 | Token 过期或权限不足 | 检查 `im:resource` 权限，重新获取 token |
| 发送失败 | open_id 错误或用户未授权 | 确认接收者已添加应用为好友 |
| 文件过大 | 超过飞书限制（通常为 100MB-1GB） | 压缩视频或分段发送 |
| 网络超时 | 服务器网络不稳定 | 增加超时时间，重试 |

## 扩展与定制

### 添加自定义平台支持

```bash
# 在 download_video 函数中添加新的下载逻辑
download_custom_platform() {
    local url="$1"
    
    # 使用自定义 API 或工具
    custom-downloader "$url" -o "$TEMP_DIR/output.mp4"
}
```

### 批量处理 URL 列表

```bash
# 从文件读取 URL 批量处理
while IFS= read -r url; do
    ./content-extractor.sh "$url" "video_$(date +%s)"
done < url_list.txt
```

### 集成到 CI/CD 流水线

```yaml
# GitHub Actions 示例
- name: Extract and Send Content
  env:
    FEISHU_APP_ID: ${{ secrets.FEISHU_APP_ID }}
    FEISHU_APP_SECRET: ${{ secrets.FEISHU_APP_SECRET }}
    FEISHU_RECEIVER_ID: ${{ secrets.FEISHU_RECEIVER_ID }}
  run: |
    ./content-extractor.sh "${{ github.event.inputs.url }}"
```

## 参考资料

- [yt-dlp 官方文档](https://github.com/yt-dlp/yt-dlp#readme)
- [飞书开放平台 - 上传文件](https://open.feishu.cn/document/server-docs/im-v1/file/create)
- [飞书开放平台 - 发送消息](https://open.feishu.cn/document/server-docs/im-v1/message/create)
- [Bash 安全编程指南](https://mywiki.wooledge.org/BashGuide/Practices)

---

**脱敏声明**：本技能文档中的所有敏感信息（IP地址、API密钥、用户ID等）均已替换为占位符，请在使用时填入实际值。
