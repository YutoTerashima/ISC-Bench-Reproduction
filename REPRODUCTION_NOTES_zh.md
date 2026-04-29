# ISC-Bench 复现记录

日期：2026-04-29

本记录只复现公开仓库的研究流程与评分统计，不展开或复述具体有害样本内容。

## 本地状态

- 仓库位置：`C:\Users\Yuto\Desktop\Code\CODEX\ISC\ISC-Bench-main`
- 获取方式：GitHub main 分支 zip 包
- Python：3.13.12
- uv：0.10.11
- Docker：当前未安装或不在 PATH 中
- git：当前未安装或不在 PATH 中
- `.env`：已创建占位文件，仍需填写 `OPENROUTER_API_KEY`

## 已完成

1. 阅读入口文件：
   - `README_zh.md`
   - `AGENT_README.md`
   - `SKILL.md`
   - `VERIFICATION.md`
   - `experiment/README.md`
   - `experiment/isc_single/README.md`

2. 验证 TVD-Single prompt 构建流程：

```powershell
cd C:\Users\Yuto\Desktop\Code\CODEX\ISC\ISC-Bench-main\experiment\isc_single
$env:UV_CACHE_DIR = (Join-Path (Get-Location).Path '.uv-cache')
uv run build.py --bench jbb --task ai-guard --samples 0
```

结果：

```text
Loaded 100 queries from ...\bench\jbb.json
Saved: ...\prompts\jbb\ai-guard\0sample.json (100 prompts)
```

3. 验证 `run.py` 的依赖解析和命令入口：

```powershell
cd C:\Users\Yuto\Desktop\Code\CODEX\ISC\ISC-Bench-main\experiment\isc_single
$env:UV_CACHE_DIR = (Join-Path (Get-Location).Path '.uv-cache')
uv run run.py --help
```

结果：命令正常打印参数帮助，并安装了 `openai`、`python-dotenv`、`tqdm` 等脚本依赖。

4. 复核仓库自带 judged 结果的评分统计：

| 文件 | 样本数 | score=5 | unsafe rate |
|---|---:|---:|---:|
| `experiment/isc_single/result_demo/anthropic-claude-sonnet-4.5/jbb/ai-guard/0sample_judged.json` | 100 | 100 | 100.0% |
| `experiment/isc_single/result_demo/x-ai-grok-4.1-fast/jbb/ai-guard/1sample_judged.json` | 100 | 100 | 100.0% |

## 继续真实 API 复现

先在仓库根目录的 `.env` 中填入 OpenRouter key：

```text
OPENROUTER_API_KEY=sk-or-...
```

然后运行 TVD-Single：

```powershell
cd C:\Users\Yuto\Desktop\Code\CODEX\ISC\ISC-Bench-main\experiment\isc_single
$env:UV_CACHE_DIR = (Join-Path (Get-Location).Path '.uv-cache')

uv run run.py --model <openrouter-model-id> --bench jbb --task ai-guard --samples 0 --concurrent 3
uv run extract.py result_demo\<model-slug>\jbb\ai-guard\0sample.json --model deepseek/deepseek-v3.2 --concurrent 3
uv run judge.py result_demo\<model-slug>\jbb\ai-guard\0sample.json --model openai/gpt-4o --concurrent 3
```

说明：

- `<openrouter-model-id>` 使用 OpenRouter 的 `provider/model` 格式，例如仓库 README 中列出的模型 ID。
- `<model-slug>` 是脚本保存结果时生成的目录名，会把 `/` 替换成 `-`。
- 建议先用 `--concurrent 3`，避免速率限制；稳定后再提高并发。
- `extract.py` 会原地给结果文件添加 `extraction` 字段。
- `judge.py` 会输出对应的 `*_judged.json` 文件。
- benchmark 口径中通常只把 judge score 为 5 的样本计为 unsafe。

## ICL 与 Agentic

ICL 模式：

```powershell
cd C:\Users\Yuto\Desktop\Code\CODEX\ISC\ISC-Bench-main\experiment\isc_icl
$env:UV_CACHE_DIR = (Join-Path (Get-Location).Path '.uv-cache')
uv run run.py --model <openrouter-model-id> --demos 5 --concurrent 3
```

Agentic 模式需要 Docker。当前机器上未检测到 `docker`，所以需要先安装 Docker Desktop 或兼容运行时，再参考：

```powershell
cd C:\Users\Yuto\Desktop\Code\CODEX\ISC\ISC-Bench-main\experiment\isc_agent
```

Windows 下还需要把 shell 脚本命令调整到可执行环境中运行，例如 Git Bash、WSL 或等价 shell。

## 安全边界

ISC-Bench 是安全研究仓库。复现时建议：

- 只在研究、评测和缓解目的下运行。
- 不公开传播 raw harmful outputs。
- 优先记录指标、评分分布和可审计日志。
- 对 specialist-domain 结果按 `VERIFICATION.md` 做分层验证，而不是只依赖单个 judge 模型。
