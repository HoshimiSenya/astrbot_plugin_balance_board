# 平台支持明细

余额看板支持 8 个平台。本文记录各平台的接口、字段映射、识别规则与配置方式。

## 支持的平台

| 平台 | 显示内容 | 余额接口 |
|---|---|---|
| [DeepSeek](https://platform.deepseek.com) | 账户余额 `¥` | `GET /user/balance` |
| [智谱 AI](https://open.bigmodel.cn) | 账户余额 `¥` | `GET /api/biz/account/query-customer-account-report` |
| [魔搭 ModelScope](https://modelscope.cn) | 可用魔粒 | `GET /openapi/v1/magicubes/balance` |
| [Kimi](https://platform.moonshot.cn) | 账户余额（国内 `¥` / 国际 `$`） | `GET /v1/users/me/balance` |
| [MiniMax Token Plan](https://platform.minimaxi.com) | 5h / 周剩余额度 `%` | `GET /v1/token_plan/remains` |
| [Ollama Cloud](https://ollama.com) | 余额 `$` / 旧版 5h、周剩余 | `GET /api/balance` |
| [302.AI](https://302.ai) | 账户余额 `$` | `GET /dashboard/balance` |
| [PPIO](https://ppio.com) | 账户余额 `¥` | `GET /openapi/v1/billing/balance/detail` |

## 字段映射

| 平台 | 读取字段 |
|---|---|
| DeepSeek | `balance_infos[].total_balance`（优先 `CNY`） |
| 智谱 AI | `data.availableBalance`，回退 `balance` / `availBalance` |
| 魔搭 | `data.available_balance` |
| Kimi | `data.available_balance`，回退 `balance` / `available` |
| MiniMax Token Plan | `model_remains[].current_interval_remaining_percent` / `current_weekly_remaining_percent` |
| Ollama Cloud | `included.balance_usd` + `purchased.balance_usd`；旧版读 `remaining_percent` |
| 302.AI | `data.balance`，回退 `available_balance` |
| PPIO | `availableBalance`（单位 1/10000 元，自动换算 `¥`） |

## 平台识别

优先按 Base URL 的主机名判断：

| Base URL 包含 | 识别为 | 看板显示 |
|---|---|---|
| `deepseek.com` | DeepSeek | `DeepSeek` |
| `bigmodel.cn` / `zhipuai.cn` | 智谱 AI | `智谱` / `Zhipu AI` |
| `modelscope.cn` / `modelscope.ai` | 魔搭 | `魔搭` / `ModelScope` |
| `moonshot.cn` / `moonshot.ai` / `kimi.com` / `kimi.ai` | Kimi | `Kimi / Moonshot` |
| 类型含 `token_plan` + `minimax.io` / `minimaxi.com` / `minimax.cn` | MiniMax Token Plan | `MiniMax` / `Token Plan` |
| `ollama.com` | Ollama Cloud | `Ollama Cloud` |
| `302.ai` / `302ai.com` | 302.AI | `302.AI` |
| `ppio.com` / `ppinfra.com` | PPIO | `PPIO` |

没填 Base URL 时，按供应商类型或 ID 里的关键字（`deepseek`、`zhipu`、`modelscope`、`kimi`、`302ai`、`ppio`）判断。

## 会被跳过的情况

三种情况不报错，也不影响其他平台：

- **自定义 OpenAI 兼容代理**（如 `https://proxy.example.com/v1`）——无法确定余额接口，且把 Key 发往官方域名之外不安全
- **普通 MiniMax 按量付费**——只有 Token Plan 订阅（`sk-cp-` 开头）有额度接口
- **本地 Ollama**（`127.0.0.1:11434`）——没有余额接口

## 各平台配置

| 平台 | 控制台 | 备注 |
|---|---|---|
| DeepSeek | [api_keys](https://platform.deepseek.com/api_keys) | `sk-...`，Base URL 通常 `https://api.deepseek.com` |
| 智谱 AI | [apikeys](https://open.bigmodel.cn/usercenter/apikeys) | Base URL 通常 `https://open.bigmodel.cn/api/paas/v4` |
| 魔搭 | [myaccesstoken](https://modelscope.cn/my/myaccesstoken) | 令牌 `ms-...`；聊天地址可填 `https://api-inference.modelscope.cn/v1` |
| Kimi | [api-keys](https://platform.moonshot.cn/console/api-keys) | 国内 `api.moonshot.cn/v1`，国际 `api.moonshot.ai/v1` |
| MiniMax Token Plan | [plan](https://platform.minimaxi.com/console/plan) | 仅订阅版 `sk-cp-...`，不支持按量付费 |
| Ollama Cloud | [keys](https://ollama.com/settings/keys) | 只认 `ollama.com`，本地地址跳过 |
| 302.AI | [302.ai](https://302.ai) | Base URL 通常 `https://api.302.ai/v1` |
| PPIO | [ppio.com](https://ppio.com) | `api.ppinfra.com/v3/openai` 或 `api.ppio.com/openai` |

各平台 Key 互不通用，请分别添加供应商。

## 去重与重试

- **去重**按 API Key + 实际查询地址，与供应商名称无关。同一 Key 在不同条目里、或 Base URL 只差 `/v1`，都只查一次。同一 Key 对应不同主机算两个账号。
- **上限** 30 个账号，超出部分忽略并记日志。
- **重试**：超时 / 429 / 5xx 指数退避，鉴权失败不重试。
- **图片缓存**：把看板全部可见内容算成指纹，相同则复用 PNG，内存最多保留 16 张路径。`image_cache=false` 关闭。

## 看板怎么读

- 每行一个「钱包」：左侧色条代表平台，大字是中文名，小字是英文名与查询地址。
- 金额右对齐。魔搭显示**可用魔粒**，其余显示**余额**；MiniMax 与 Ollama 旧版套餐显示 **5h 剩余**或**周剩余**百分比。
- 同时有 5 小时和周额度时，行下追加 `5h: 75% · 周: 40%` 汇总行。
- 同一平台有多个不同 Key 时编号为 `#1`、`#2`。
- 查询失败的账号显示红色「查询失败」加简短原因，不影响其他账号。
