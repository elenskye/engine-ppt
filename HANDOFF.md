# HANDOFF

更新：2026-11-27 · 本机 Claude 建仓库

> 准则（2026-11-29）：不再用云端开发，GUIDE 去掉了云端 Claude 那一方（总仓库 `docs/decisions/0014`），`CLAUDE.md`「二」「四」照新的重新生成。

> 准则更新（2026-11-28）：「五」加了「花钱的规矩」（一次超过 $0.5 或算不出、这个服务 24 小时合计超过 $5 才问站主，按服务分开，引擎算、引擎记共用账本，总仓库 `docs/decisions/0011`）和「清理」（`./scripts/clean.sh`：开工、每轮 commit 之后、发版打 tag 之后三档，中间产物放 `local/runs/v<版本>/`、`local/tmp/`，`0013`）；「三」加了「引擎带的大文件」（App 用 `cp -c` 放一份 APFS 克隆，`0012`）。共用的代码是 engine-core v0.4.0 的 `spend` 和 `engine-clean`。本引擎还没开工：开工时照 GUIDE「七」加 `scripts/clean.sh` 和开工钩子。11-27 的「改用到的引擎」（「二」末尾，`0009`）照旧。

## 现在在哪

只建了仓库，还没开工（总仓库排在 engine-txt 之后）。开工时先问站主程度，从 v0.1.0 计划写起。只有 `CLAUDE.md`（开发准则照抄总仓库 `GUIDE.md`）、`README.md`、`ROADMAP.md`（版本大纲）。还没有代码，所以也没有 `scripts/check.sh`。

## 等你

1. GitHub 上建 `elenskye/engine-ppt`，照对话里给的命令加远端、push。
2. 要开工时说一声。

## 下一轮

开工时照总仓库 `GUIDE.md`「七」写 v0.1.0 的设计稿和 v0.2.0 的 Phase 计划。
