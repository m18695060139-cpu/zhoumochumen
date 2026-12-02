# 火山引擎豆包语音 TTS · 免费接入教程

> 来源：飞书知识库 `火山引擎豆包语音 TTS · 免费接入教程`；node_token: `XRoewbUOJip4xwkpMescCPv5ntg`；文档链接：https://my.feishu.cn/docx/UnFTdZ29Co16hqxZmqYcbUkznip

<callout emoji="💡">
一句话总结：火山引擎「豆包语音合成模型 2.0」开通即送免费试用额度，拿到一个 API Key 就能给 AI 视频 Skill（如 whiteboard-video）配音。本页为 2026-10-07 实操整理（含踩坑记录），收录自社群群分享资料。
</callout>

# 0. 能拿到什么

| 项目 | 说明 |
|-|-|
| 服务 | 豆包语音合成模型 2.0（Seed-TTS 2.0） |
| 费用 | 开通后有免费试用额度（具体额度以控制台「开通管理」为准） |
| 凭证 | 新版控制台：一个 API Key 就够；旧版：APP ID + Access Token |
| 接口 | https://openspeech.bytedance.com/api/v3/tts/unidirectional（HTTP 流式） |

# 1. 注册并进入豆包语音控制台

打开火山引擎控制台，注册 / 登录（一般需要实名认证才能领免费额度），进入「豆包语音」。

⚠️ 一定切到新版：左上角「新版已上线 → 立即体验」，或顶部横幅「立即体验新版 →」。旧版是「应用管理 → 创建应用」那套 APP ID 流程，步骤多，不推荐。

# 2. 开通语音合成模型 2.0（领免费额度）

新版左侧菜单 → 语音合成（或「开通管理」）；右上「快捷 API 接入」→ STEP2「选择模型并开通」→ 选「豆包语音合成模型 2.0」→ 开通，看到「已开通」就行。

注意右上角的项目（一般是 default（默认项目）），后面建 Key 要在同一个项目里。

# 3. 创建 API Key

左侧菜单 → API Key → 创建。

⚠️ 先开通服务，再建 Key。先建的 Key 可能拿不到后开通的服务权限（见踩坑 1）。复制 Key 后只粘贴到本地配置文件里，不要发到聊天、截图、提交到 Git。

# 4. 选音色 + 资源 ID（必须配对）

音色在左侧「音色库」里复制 ID。资源 ID 必须和音色家族对上，否则报错：

| 音色类型 | 音色 ID 样子 | 资源 ID |
|-|-|-|
| 官方 2.0 音色 | zh_male_liufei_uranus_bigtts（\*\_uranus_bigtts） | seed-tts-2.0 |
| 官方 1.0 音色 | zh_female_shuangkuaisisi_moon_bigtts 等 | seed-tts-1.0 |
| 声音复刻（自己的声音） | S\_ 开头 | volc.megatts.default |

# 5. 填进配置（以 whiteboard-video 为例）

用记事本或编辑器打开配置文件：

```powershell
notepad "$env:USERPROFILE\.claude\skills\whiteboard-video\.env"
```

写入以下内容（等号两边不要空格、不要引号）：

```bash
VOLC_TTS_API_KEY=你的Key
VOLC_TTS_RESOURCE_ID=seed-tts-2.0
VOLC_TTS_VOICE=zh_male_liufei_uranus_bigtts
```

# 6. 测试一下

用 PowerShell 直接打接口（把「你的Key」换成真实 Key）：

```powershell
$h = @{ "X-Api-Key"="你的Key"; "X-Api-Resource-Id"="seed-tts-2.0"; "Content-Type"="application/json" }

$b = '{"user":{"uid":"test"},"req_params":{"text":"你好，这是一段配音测试。","speaker":"zh_male_liufei_uranus_bigtts","audio_params":{"format":"mp3","sample_rate":24000}}}'

Invoke-WebRequest https://openspeech.bytedance.com/api/v3/tts/unidirectional -Method Post -Headers $h -Body ([Text.Encoding]::UTF8.GetBytes($b)) -UseBasicParsing | Select-Object StatusCode
```

返回 200 就通了（返回体是一串含 base64 音频的 JSON）。

# 7. 踩坑记录

## 坑 1：403 / 45000030 requested resource not granted

```bash
[resource_id=volc.seedtts.default] requested resource not granted
```

含义：Key 是有效的，但这个 Key 没有该模型的权限。排查顺序：

- 控制台里模型是否显示「已开通」？
- Key 和开通的服务是否在同一个项目（如 default）？
- 开通之后重建一个 Key 换上——实测这一步解决。
- 刚开通的服务可能要等几分钟生效。

## 坑 2：资源 ID 和音色不配对

2.0 音色配了 seed-tts-1.0，或复刻音色没配 volc.megatts.default，都会失败。对照第 4 节的表。

## 坑 3：Key 泄露

Key 发到了聊天 / 截图里 → 控制台删掉，重建一个新的。

## 坑 4：Windows 没有 winget，装不了 FFmpeg

配音 Skill 一般还要 FFmpeg 转码。Windows 10 没有 winget 时，手动装：下载 https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.zip（FFmpeg 官网推荐的 Windows 构建）；解压到 %LOCALAPPDATA%\ffmpeg，把其中的 bin 加进用户 PATH；新开一个终端，ffmpeg -version 有输出即可。

# 8. 额度怎么省着用

- 控制台「用量统计」随时看还剩多少免费额度。
- 先用短文本测试，确认音色满意再整篇合成。

# 相关资源

- 官方文档：[火山引擎豆包语音 TTS 文档](https://docs.volcengine.com/docs/6561/1598757)

<callout emoji="📌">
来源：X 用户 @Summer_ikiki（一碗咕咪酱·AI GTM）于 2026-10-07 发布的实操教程整理（外部第三方资料）。仅供学习交流。
</callout>

本页收录：2026-10-10 收录自社群群分享的「火山引擎豆包语音 TTS · 免费 API 申请与接入教程」。
