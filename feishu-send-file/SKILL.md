# Feishu 发送文件技能

通过飞书 API 直接发送文件（视频、文档等）给指定用户。

## 使用场景

- 发送下载的视频文件
- 发送生成的报告/文档
- 发送图片等媒体文件

## 前置条件

1. **飞书应用凭证**：
   - `app_id`：应用 ID
   - `app_secret`：应用密钥

2. **用户 open_id**：接收者的飞书 open_id

3. **API 权限**（已申请）：
   - `im:resource` - 上传文件资源
   - `im:message:send_as_bot` - 以机器人身份发送消息

## 使用方法

### 方式一：使用脚本

```bash
# 设置变量
APP_ID="cli_xxxxx"
APP_SECRET="xxxxx"
RECEIVER_ID="ou_xxxxx"
FILE_PATH="/path/to/video.mp4"

# 获取 tenant_access_token
TOKEN_RESPONSE=$(curl -s -X POST \
  "https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal" \
  -H "Content-Type: application/json" \
  -d "{\"app_id\": \"$APP_ID\", \"app_secret\": \"$APP_SECRET\"}")

TENANT_TOKEN=$(echo "$TOKEN_RESPONSE" | grep -o '"tenant_access_token":"[^"]*"' | cut -d'"' -f4)

# 上传文件
UPLOAD_RESPONSE=$(curl -s -X POST \
  "https://open.feishu.cn/open-apis/im/v1/files" \
  -H "Authorization: Bearer $TENANT_TOKEN" \
  -F "file_type=stream" \
  -F "file_name=$(basename $FILE_PATH)" \
  -F "file=@$FILE_PATH")

FILE_KEY=$(echo "$UPLOAD_RESPONSE" | grep -o '"file_key":"[^"]*"' | head -1 | cut -d'"' -f4)

# 发送消息
SEND_RESPONSE=$(curl -s -X POST \
  "https://open.feishu.cn/open-apis/im/v1/messages?receive_id_type=open_id" \
  -H "Authorization: Bearer $TENANT_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{
    \"receive_id\": \"$RECEIVER_ID\",
    \"msg_type\": \"file\",
    \"content\": \"{\\\"file_key\\\":\\\"$FILE_KEY\\\"}\"
  }")

echo "$SEND_RESPONSE"
```

### 方式二：使用工具函数

如果可用，使用封装好的工具：

```python
# 伪代码示例
feishu_send_file(
    file_path="/path/to/video.mp4",
    receiver_open_id="ou_xxxxx",
    app_id="cli_xxxxx",
    app_secret="xxxxx"
)
```

## 成功标志

发送成功返回：
```json
{
  "code": 0,
  "data": {
    "message_id": "om_xxxxx",
    "msg_type": "file",
    ...
  },
  "msg": "success"
}
```

## 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| code: 11201 | 权限不足 | 检查 `im:resource` 和 `im:message:send_as_bot` 权限 |
| file_key 为空 | 上传失败 | 检查文件路径和权限 |
| 收不到消息 | open_id 错误 | 确认接收者 open_id 正确 |

## 参考资料

- [飞书上传文件 API](https://open.feishu.cn/document/server-docs/im-v1/file/create)
- [飞书发送消息 API](https://open.feishu.cn/document/server-docs/im-v1/message/create)
