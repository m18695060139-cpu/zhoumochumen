# 诗泉 · 中国古诗词 API

> 来源：飞书知识库 `诗泉 · 中国古诗词 API`；node_token: `MYwJwNLt0in18ukpCUKcIH36nvc`；文档链接：https://my.feishu.cn/docx/JJQrdkNH8o91B5xRTrDciKDannY

<callout emoji="💡">
「诗泉」是一个用 Go 写的高性能中国古诗词 API：把开源的近 40 万首诗词做成接口，支持随机推荐、搜索、按作者 / 朝代 / 体裁筛选，还能一键切换简繁体。完全免费、无需注册，Docker 一行命令即可自部署，适合小程序、网站、AI Agent、飞花令、学习练习等场景。本页收录自社群群分享资料。
</callout>

# 一、这是什么

诗泉（chinese-poetry-api）是 GitHub 上一个 3.3k+ Star 的开源项目，把近 40 万首诗词做成了 API 服务：随机推荐、全文搜索、按作者 / 朝代 / 体裁筛选、简繁切换都有，Go 语言实现、高并发，官方提供 Docker 镜像，完全免费、不用注册。

# 二、核心能力

| 能力 | 说明 |
|-|-|
| 高性能 | Go 语言，高并发；简繁转换约 300ns/op |
| 海量数据 | 唐诗、宋词、元曲、诗经、楚辞等，约 37–40 万首 |
| 搜索 | 全文搜索 + 按标题 / 内容 / 作者搜 |
| 简繁双语 | 同一库存简繁，?lang=zh-Hans 或 zh-Hant 切换 |
| 双接口 | REST API + GraphQL 都支持 |
| 限流保护 | 内置 IP 限流，防止滥用 |
| 容器化 | 官方 Docker 镜像，支持 amd64 / arm64 |
| 智能分类 | 按朝代、作者、诗词体裁分类 |

# 三、数据量

基于 chinese-poetry 开源数据（修正版），最新约 37.1 万首、作者约 1.36 万、覆盖 11 个朝代。各体裁数量：

| 体裁 | 数量 | 体裁 | 数量 |
|-|-|-|-|
| 五言绝句 | 16,860 | 七言绝句 | 82,744 |
| 五言律诗 | 59,681 | 七言律诗 | 68,696 |
| 宋词 | 21,347 | 元曲 | 10,904 |
| 乐府诗 | 6,714 | 其他 | 约 7 万+ |

# 四、快速用起来

## 方案一：Docker 一行命令（自部署）

```bash
docker run -d -p 1279:1279 palemoky/chinese-poetry-api:latest
```

跑起来后访问 http://localhost:1279 即可，容器会自动下载数据库。

## 方案二：在线版（不用部署）

直接请求 https://poetry.palemoky.com，免费、无需注册，有基础频率限制。

# 五、常用接口示例

下面以本地为例（把 localhost:1279 换成 poetry.palemoky.com 就是在线版）：

```bash
# 随机一首诗（最常用）
curl "http://localhost:1279/api/v1/poems/random"

# 指定作者
curl "http://localhost:1279/api/v1/poems/random?author=李白"

# 指定体裁 + 朝代
curl "http://localhost:1279/api/v1/poems/random?type=五言绝句&dynasty=唐"

# 飞花令（带某个字）
curl "http://localhost:1279/api/v1/poems/random?char=春"

# 搜索
curl "http://localhost:1279/api/v1/poems/search?q=静夜思"
curl "http://localhost:1279/api/v1/poems/search?q=月&type=content"

# 简繁切换（默认简体，加 lang=zh-Hant 切繁体）
curl "http://localhost:1279/api/v1/poems/random?lang=zh-Hant"

# 其他
curl "http://localhost:1279/api/v1/stats"          # 统计
curl "http://localhost:1279/api/v1/authors"        # 作者列表
curl "http://localhost:1279/api/v1/dynasties"      # 朝代
curl "http://localhost:1279/api/v1/types"          # 体裁
```

# 六、搜索类型

| 类型 | 说明 | 示例 |
|-|-|-|
| all | 全文（默认） | ?q=月 |
| title | 标题 | ?q=静夜思&type=title |
| content | 内容 | ?q=床前明月光&type=content |
| author | 作者 | ?q=李白&type=author |

# 七、适合做什么

- 自己玩：随机诗词、飞花令
- 小程序 / H5：每日一句、诗词闯关
- AI / Agent：给大模型接一个可靠的古诗词数据源
- 网站组件：随机诗词、检索功能
- 学习练习：当 API 练习对象，或者按朝代 / 作者系统看诗

# 八、相关链接

- GitHub 仓库：[palemoky/chinese-poetry-api](https://github.com/palemoky/chinese-poetry-api)
- 在线体验：[poetry.palemoky.com](https://poetry.palemoky.com)
- 原始数据：[chinese-poetry](https://github.com/chinese-poetry/chinese-poetry)
- 开源协议：GPL-3.0，完全开源免费

<callout emoji="📌">
来源：GitHub 开源项目 chinese-poetry-api（外部第三方资料）。项目版权归原作者所有，仅供学习交流。
</callout>

本页收录：2026-10-10 收录自社群群分享的「诗泉 · 中国古诗词 API」资料。
