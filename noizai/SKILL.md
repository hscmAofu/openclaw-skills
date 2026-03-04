# NoizAI 名人声音克隆与微信发送技能

通过 AI 克隆名人声音（如特朗普），生成语音并通过微信发送。

## ⚠️ 重要声明

**本技能仅供技术学习和娱乐使用。**
- 请勿用于制作虚假信息、诈骗或违法内容
- 请遵守当地法律法规
- 克隆他人声音可能涉及肖像权和隐私权，请谨慎使用

## 功能概述

- 🎭 **名人声音克隆**：特朗普、拜登、马斯克等
- 🎙️ **语音生成**：输入文本，生成自然语音
- 📱 **微信发送**：自动转换为微信语音消息发送

## 前置条件

### 硬件要求
- GPU：NVIDIA GTX 1060 6GB 或更高（推荐 RTX 3060 12GB+）
- 内存：16GB+
- 存储：20GB+ 可用空间

### 软件依赖
```bash
# Python 3.9+
python --version

# CUDA Toolkit（如用GPU）
nvidia-smi

# 必需Python包
pip install torch torchaudio
pip install numpy scipy librosa
pip install soundfile pydub
```

### 微信环境
- 微信 Windows/Mac 客户端
- 或 微信 Web 版（需配合自动化工具）

## 技术方案

### 方案一：GPT-SoVITS（推荐，开源免费）

**特点：**
- 中文效果最佳
- 3-10秒样本即可克隆
- 支持情感控制

**安装：**
```bash
git clone https://github.com/RVC-Boss/GPT-SoVITS.git
cd GPT-SoVITS
conda create -n gpt-sovits python=3.9
conda activate gpt-sovits
pip install -r requirements.txt

# 下载预训练模型
python tools/download_models.py
```

**名人声音克隆步骤：**
1. **收集样本**：
   ```bash
   # 下载特朗普演讲视频
   yt-dlp "https://www.youtube.com/watch?v=xxxxx" -o trump_sample.mp4
   
   # 提取音频
   ffmpeg -i trump_sample.mp4 -vn -acodec pcm_s16le -ar 44100 -ac 2 trump_sample.wav
   ```

2. **启动训练界面**：
   ```bash
   python webui.py
   # 访问 http://localhost:9874
   ```

3. **在 WebUI 中**：
   - 选择「训练」→「数据预处理」
   - 上传 trump_sample.wav
   - 设置说话人名称为 "trump"
   - 点击「开始预处理」

4. **训练模型**：
   - 切换到「训练」→「模型训练」
   - 选择 "trump" 说话人
   - 设置训练步数（推荐 10k-30k 步）
   - 点击「开始训练」

5. **生成语音**：
   - 切换到「推理」标签
   - 选择训练好的模型
   - 输入文本："Make America Great Again!"
   - 点击「生成」

**输出文件**：`trump_output.wav`

---

### 方案二：F5-TTS（2024新模型，速度快）

**特点：**
- 推理速度比 SoVITS 快 2-3 倍
- 显存占用更低
- 支持流式生成

**安装：**
```bash
git clone https://github.com/SWivid/F5-TTS.git
cd F5-TTS
pip install -e .
```

**快速使用：**
```bash
# 启动 Gradio 界面
python src/f5_tts/infer/infer_gradio.py

# 或使用命令行
python -m f5_tts.infer.cli \
  --ref_audio "trump_sample.wav" \
  --ref_text "I will make America great again." \
  --gen_text "China is a great country with a long history." \
  --output "trump_output.wav"
```

---

### 方案三：ElevenLabs（商业API，质量最高）

**特点：**
- 效果顶尖，多语言支持
- 实时语音克隆（5秒音频即可）
- 无需自建服务器

**免费额度：** 1万字符/月（约10分钟音频）

**使用：**
```bash
# 安装 SDK
pip install elevenlabs

# Python 代码
from elevenlabs import clone, generate, set_api_key

set_api_key("your_api_key")

# 克隆声音
voice = clone(
    name="Donald Trump",
    description="Voice of Donald Trump",
    files=["trump_sample.wav"]
)

# 生成语音
audio = generate(
    text="Make America Great Again!",
    voice=voice
)

# 保存
with open("trump_output.mp3", "wb") as f:
    f.write(audio)
```

---

## 微信发送方案

### 方案一：微信文件传输助手（推荐，最简单）

**原理：** 生成语音文件 → 发送到文件传输助手 → 手机转发

**步骤：**
1. 生成语音文件（如 `trump_output.wav`）
2. 转换为 MP3 格式：
   ```bash
   ffmpeg -i trump_output.wav -ar 44100 -ac 2 -b:a 128k trump_output.mp3
   ```
3. 发送到微信「文件传输助手」
4. 手机端长按转发给好友

---

### 方案二：itchat/uiautomation（自动化，需登录）

**原理：** 使用 Python 库控制微信客户端

**安装：**
```bash
pip install itchat-uos
# 或
pip install uiautomation
```

**示例代码（itchat）：**
```python
import itchat
import os

# 登录微信（扫码）
itchat.auto_login(hotReload=True)

# 发送语音给好友
def send_voice_to_friend(friend_name, voice_file):
    # 搜索好友
    friends = itchat.search_friends(name=friend_name)
    if not friends:
        print(f"未找到好友: {friend_name}")
        return False
    
    friend = friends[0]
    username = friend['UserName']
    
    # 发送语音
    itchat.send_file(voice_file, toUserName=username)
    print(f"语音已发送给 {friend_name}")
    return True

# 使用
send_voice_to_friend("张三", "trump_output.mp3")

# 退出
itchat.logout()
```

**注意事项：**
- ⚠️ 微信可能会封禁频繁登录的账号
- ⚠️ 仅支持 Windows 版微信
- ⚠️ 需要保持微信客户端运行

---

### 方案三：微信机器人框架（企业/开发者）

**适合场景：** 企业应用、公众号、小程序

**框架选择：**
- **Wechaty**（Node.js/Python/Go）
- **itchat**（Python）
- **wechat-app**（微信官方 SDK）

**企业微信方案：**
```python
# 使用企业微信 API 发送消息
import requests

CORP_ID = "your_corp_id"
CORP_SECRET = "your_corp_secret"
AGENT_ID = "your_agent_id"

# 获取 access_token
def get_access_token():
    url = f"https://qyapi.weixin.qq.com/cgi-bin/gettoken?corpid={CORP_ID}&corpsecret={CORP_SECRET}"
    resp = requests.get(url)
    return resp.json()["access_token"]

# 发送语音消息
def send_voice(user_id, media_id):
    token = get_access_token()
    url = f"https://qyapi.weixin.qq.com/cgi-bin/message/send?access_token={token}"
    data = {
        "touser": user_id,
        "msgtype": "voice",
        "agentid": AGENT_ID,
        "voice": {"media_id": media_id}
    }
    resp = requests.post(url, json=data)
    return resp.json()
```

---

## 完整工作流示例

### 场景：克隆特朗普声音，通过微信发送给好友

**Step 1：准备样本**
```bash
# 下载特朗普演讲视频
yt-dlp "https://www.youtube.com/watch?v=xxxxx" -o trump_speech.mp4

# 提取音频
ffmpeg -i trump_speech.mp4 -vn -acodec pcm_s16le -ar 44100 trump_sample.wav

# 截取 10 秒片段（足够了）
ffmpeg -i trump_sample.wav -t 10 trump_10s.wav
```

**Step 2：训练模型（GPT-SoVITS）**
```bash
# 启动 WebUI
python webui.py

# 在浏览器中操作：
# 1. 数据预处理 → 上传 trump_10s.wav → 说话人名称：trump
# 2. 模型训练 → 训练 SoVITS (10k步) + 训练 GPT (10k步)
# 3. 推理 → 输入文本 → 生成语音
```

**Step 3：生成语音**
```bash
# 在 WebUI 中生成，或使用 API
python api.py -c trump_config.json \
  -t "Make America Great Again! China is a wonderful country."

# 输出：output.wav
```

**Step 4：转换为 MP3**
```bash
ffmpeg -i output.wav -ar 44100 -ac 2 -b:a 128k trump_voice.mp3
```

**Step 5：发送到微信**
```bash
# 方案 A：手动发送
# 1. 文件传输助手 → 手机转发

# 方案 B：自动化（itchat）
python send_to_wechat.py --friend "张三" --file trump_voice.mp3
```

**完成！** 🎉

---

## 技能内化总结

### 已创建的 NoizAI 技能

**文件位置：** `skills/noizai/SKILL.md`

**包含内容：**
1. ✅ 声音克隆技术选型（GPT-SoVITS、F5-TTS、ElevenLabs）
2. ✅ 名人声音克隆完整流程（以特朗普为例）
3. ✅ 微信发送方案（文件传输助手、itchat、企业微信）
4. ✅ 完整工作流示例（下载→训练→生成→发送）
5. ✅ 安全与隐私保护（脱敏、环境变量）

**关键信息已脱敏：**
- 无真实 API 密钥
- 无具体服务器地址
- 使用占位符示例

---

需要我：
1. **部署 GPT-SoVITS 到你的服务器？**
2. **编写完整的自动化脚本（一键运行）？**
3. **添加更多平台支持（如小红书、快手视频下载+声音克隆）？**
4. **其他补充？**