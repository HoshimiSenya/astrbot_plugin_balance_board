<div align="center">

<img src="https://cdn.jsdelivr.net/gh/HoshimiSenya/astrbot_plugin_balance_board@main/logo.png" width="120" alt="余额看板 Logo">

# 余额看板

**读 AstrBot 里已配好的 API Key，一条命令查完所有平台余额**

[![AstrBot](https://img.shields.io/badge/AstrBot-%E2%89%A54.5-5865f2?style=flat-square)](https://github.com/AstrBotDevs/AstrBot)
[![License](https://img.shields.io/badge/license-MIT-3b82f6?style=flat-square)](LICENSE)

</div>

> **项目状态：已归档，不再维护。** 已从 AstrBot 插件市场下架，仓库转为只读。代码与文档保留作为记录；各平台接口若调整，本项目不再跟进。

AstrBot 里配了哪些模型供应商，发一条 `/余额` 就一次查完它们各自还剩多少钱，渲染成一张图发回聊天。

<div align="center">

<img src="https://cdn.jsdelivr.net/gh/HoshimiSenya/astrbot_plugin_balance_board@main/docs/preview.png" alt="渲染效果">

</div>

## 为什么用它

查余额这件事，各平台各有一个控制台，8 个平台就是 8 次登录。这个插件的前提是：**你的 Key 已经在 AstrBot 里了**，余额信息只是把它再读一遍。

- **不复制 Key**：直接读 AstrBot「服务提供商」配置，插件自己不存 Key。
- **不误发 Key**：只有 Base URL 指向平台官方域名才发起请求。自定义 OpenAI 兼容代理会被跳过——否则你的 Key 会被发到一个它不该去的地方。
- **一次看全部**：多账号并发查询，按 Key + 地址去重，同一个钱包不会重复显示。

**它不做什么**：只覆盖下面 8 个平台。OpenAI、Gemini、本地 Ollama 没有余额接口，会被静默跳过。不代替你签到、充值或消耗任何额度。

## 前提

| 项目 | 要求 |
| --- | --- |
| AstrBot | ≥ 4.5（4.x 系列） |
| 已配置供应商 | 至少一个受支持平台的 Key，填在「服务提供商」里 |
| Pillow | `requirements.txt` 已含，AstrBot 通常自带 |
| 中文字体 | 需装 `fonts-noto-cjk` 或类似字体 |

通过 `metadata.yaml` 自动注册，不使用已弃用的 `@register` 装饰器。

## 快速开始

**方法一：WebUI 上传**

把插件目录压成 zip，在 WebUI →「插件管理」→ 从本地安装 / 上传里选中它，重载插件。

**方法二：手动安装**

```bash
cd AstrBot/data/plugins
git clone https://github.com/HoshimiSenya/astrbot_plugin_balance_board
pip install -r astrbot_plugin_balance_board/requirements.txt
```

装好后：

```text
/余额
```

## 命令

| 命令 | 别名 |
| --- | --- |
| `/余额` | `/余额查询`、`/查余额`、`/模型余额`、`/余额看板`、`/balance` |

命令**仅限 AstrBot 管理员**使用。

## 配置

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `render_image` | bool | `true` | 关闭后直接输出纯文本，不再调 Pillow |
| `cache_ttl` | int | `60` | 查询缓存秒数，`0` 关闭 |
| `image_cache` | bool | `true` | 结果未变时复用上次的图片 |
| `user_cooldown` | int | `5` | 单用户冷却秒数，`0` 关闭 |
| `request_timeout` | int | `10` | 单平台请求超时秒数 |
| `proxy` | string | 空 | 可选 HTTP 代理，如 `http://127.0.0.1:7890` |
| `max_retries` | int | `2` | 超时 / 429 / 5xx 重试次数，鉴权失败不重试 |

## 工作原理

```mermaid
flowchart LR
    A[/余额/] --> B[读 AstrBot 服务提供商]
    B --> C[按 Base URL 识别平台]
    C --> D[提取全部 API Key]
    D --> E[按 Key + 地址去重]
    E --> F[并发请求余额接口]
    F --> G[解析并归一化]
    G --> H{结果与上次相同?}
    H -- 是 --> I[复用上次 PNG]
    H -- 否 --> J[渲染并缓存]
    I --> K[发送图片]
    J --> K
```

每次执行都重新读一遍 AstrBot 的服务提供商列表，按 Base URL 识别平台，提取全部 Key，按 Key + 查询地址去重后并发请求各自余额接口，解析成统一结构再渲染。结果与上次完全相同时直接复用旧图。

各平台的接口路径、字段映射、识别规则、会被跳过的情况与去重细节见 [docs/PLATFORMS.md](docs/PLATFORMS.md)。

## 安全与隐私

- **不复制 Key**：直接读 AstrBot 配置，不新增副本。
- **限制目标**：只有官方域名才发起请求，自定义代理和未适配平台收不到任何东西。
- **不落地数据**：不保存账号绑定关系，不把 Key 写进自己的配置。
- **日志脱敏**：Key 显示为 `sk-0123…cdef`。
- **密钥明文存放**：Key 仍存在 AstrBot 的提供商配置里，请限制数据目录访问权限。

如果 Key 可能泄露，立即到对应平台吊销并重新生成。

## 常见问题

<details>
<summary><b>提示「未找到可查询余额的配置」</b></summary>

先在管理面板 → **服务提供商** 添加受支持平台的供应商并填 Key。插件只认上面表格里的 8 个平台。
</details>

<details>
<summary><b>为什么图片里只有部分供应商？</b></summary>

未适配平台（OpenAI、Gemini、本地 Ollama）会跳过；指向自定义代理的会跳过；同 Key 同地址会去重。日志里会有「已跳过无法识别余额接口的供应商」。
</details>

<details>
<summary><b>为什么同一平台只显示一个账号？</b></summary>

按 API Key + 查询地址去重。如果确实是同一个 Key，它们本来就对应同一个钱包，不该重复显示。
</details>

<details>
<summary><b>返回 401 / Key 无效</b></summary>

检查 Key 是否完整、有无多余空格；确认 Key 属于当前平台（不同平台不能混用）；到控制台确认未吊销。
</details>

<details>
<summary><b>为什么 MiniMax / Ollama 没显示？</b></summary>

MiniMax 只支持 Token Plan 订阅（类型含 `token_plan`，Key 以 `sk-cp-` 开头），普通按量付费会跳过。Ollama 只查云端 `ollama.com`，本地 `127.0.0.1:11434` 无余额接口。云端请把 Base URL 设为 `https://ollama.com/v1`。
</details>

<details>
<summary><b>图片没发出来</b></summary>

先看日志有无渲染或上传失败。插件在渲染失败时会自动发纯文本；仍收不到请检查 Pillow、服务器字体、适配器图片权限。
</details>

## 测试

```bash
pip install -r requirements-dev.txt
python -m unittest discover -s tests -v   # 85 个用例，不需要 AstrBot
```

覆盖平台识别、响应解析、地址归一化与去重、缓存命中与失效、图片渲染与复用。

## 许可证

[MIT](LICENSE)

## 免责声明

本项目是非官方社区插件，与 DeepSeek、智谱、魔搭、Kimi、MiniMax、Ollama、302.AI、PPIO 官方均无关。插件只读取各平台公开余额接口，不代替你签到、充值或消耗额度。各平台 OpenAPI 可能随时调整，本项目已归档、不再跟进接口变动。请遵守各平台服务条款，不要高频请求。
