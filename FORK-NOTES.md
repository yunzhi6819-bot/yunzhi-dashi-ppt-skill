# FORK-NOTES — dashi-ppt-skill 复刻（仓库：yunzhi6819-bot/Renhuai123-dashi-ppt-skill）

上游：chuspeeism/dashi-ppt-skill（AGPL-3.0，导出引擎为专有组件例外）
本仓库由账号 yunzhi6819-bot 托管；基于上游提交 d2b7538（源码 v0.4.14；npm latest 为 0.4.5，源码领先）

## 与上游的差异

1. `skills/dashi-ppt/project/scripts/preview-freshness.mjs` — 兜底补丁：`npm run render:themes` 不可用时（见下方上游缺陷），预览默认主题样机会输出清晰错误并跳过，不再只报原生失败。
2. 本文件。

## 上游缺陷（已记录，不改逻辑）

- 默认 `npm run preview:start`（主题样机，serveRoot=`output/theme-preview/ppt`）会运行 `render:themes`，但源码与 npm 包都**没有**该脚本，也没有 `examples/component-decks/all-themes-showcase.jsx`（preview-freshness.mjs 的输入引用指向它）→ 默认主题样机不可构建。
- 影响范围：仅"无参预览主题样机"。用户自己生成的 deck（`preview:start <deck>/ppt <port>`，非默认 serveRoot）不走此分支，正常。
- 跟进建议：在上游 issue 报缺失（脚本 + 样机输入），或上游修好后用 `git fetch upstream` 合并。

## 安全审计（2026-12-28 实查）

**许可证边界**
- 根 LICENSE：AGPL-3.0 — 可自由使用/修改/分发（含商业）；若分发修改版，或基于修改版通过网络提供 SaaS 服务，须以 AGPL-3.0 公开对应源代码。
- `project/packages/html-deck-to-pptx`（导出引擎 v0.1.0）：**专有**，"licensed, not open-sourced"，仅授权作为本 skill 组成部分使用；不得单独提取/复制/再分发。其 v0.2.7 及之前历史版曾为 MIT，仅对历史版有效——**复刻不得改写/再许可此专有组件**，本复刻原样保留。

**数据与网络**
- 内容零上传：文档/PPT 内容不发任何服务器，生成/编辑/导出均在本机，成品离线可开（上游 README  FAQ 亦如此；代码审计未发现内容回传）。
- 运行时唯一外网：① npm 依赖安装；② 静默版本检查 — 每次任务完成后 `scripts/check_latest_version.mjs` GET `https://registry.npmjs.org/dashi-ppt-skill/latest`（只取版本号，不上传内容；SKILL.md 要求每次完成后跑，输出才提醒更新）。不想每次都有这次请求时，可在 fork 里删/注释 SKILL.md 该步（属行为变更，已记录）。
- 未发现 telemetry/内容上传代码（scripts/src 扫描 fetch/WebSocket/https.request/axios 无命中，除上述版本检查与 npm 自身）。
- 安装器 `npx dashi-ppt-skill@latest`：把 skill 复制到探测到的 agent skills 目录（`~/.agents/skills`、`~/.claude/skills`、`~/.codex/skills`、`~/.config/agents/skills`；`--all` 全部、`--dir` 指定），并管理 `.npmrc` 镜像设置与 node_modules 更新。package.json 无 install 钩子（无 postinstall 执行任意代码）。

**本地服务暴露面**
- 预览服务器默认绑定 `127.0.0.1`（仅本机）；需要 LAN 共享须显式 `HOST=0.0.0.0`（README/代码均如此）。导出接口仅本机（README：导出接口只对本机开放）。
- 若设 `HOST=0.0.0.0`：建议用 `preview:https`（自签证书）或主机防火墙限制；不要裸 HTTP 暴露到公网。

## 验证记录（2026-12-28，Node v26.13.1，Chrome/Edge 已装）

- `npm ci`：成功（35 packages）。npm 11 的 allowScripts 拦下 esbuild postinstall → 需 `npm install-scripts approve esbuild` + `npm rebuild esbuild`（或用户按自己的 npm 策略处理）。
- `check_latest_version.mjs`：静默 exit 0（无更新提示）。
- `npx dashi-ppt-skill@latest --dir <test>`：成功（装 v0.4.5；源码 0.4.14，npm 落后）。
- 端到端冒烟（scaffold → validate → render → preview → export）：见下方执行结果（补充）。

## 安全使用清单

- 默认即可用：本机预览、零内容上传；无需额外配置。
- 不要习惯性设 `HOST=0.0.0.0`；确需 LAN 时用 HTTPS 预览或限速防火墙。
- 保持专有导出引擎在 skill 包内（不要单独分发 `html-deck-to-pptx`）。
- npm 来源：默认官方 registry 即可；仅在故意使用镜像时设 registry（安装器会探测/锁定 .npmrc）。
- 需要"每次零外网"：移除 SKILL.md 里版本检查步（或用本复刻修改）。
- 分发/改造本复刻：AGPL-3.0 要求公开对应源代码（含你的修改）；专有引擎部分仍受专有许可约束，不得再许可。

## 使用方式

- 安装：`npx dashi-ppt-skill@latest`（国内镜像：`npx --registry=https://registry.npmmirror.com dashi-ppt-skill@latest`），或把本仓库 `skills/dashi-ppt` 放进 agent skills 目录。
- 生成：按 SKILL.md 工作流（写 page-content-pack → `goal:scaffold` → `validate:goal-spec` → `render:goal` 得到 `ppt/index.html`）。
- 预览自己的 deck：`npm run preview:start -- <deck>/ppt <port>`（默认 127.0.0.1:4178，端口自动扫描）。
- 导出：`npm run export:pptx -- <deck>/ppt <out.pptx>`（PDF：`export:pdf`）；需本机 Chrome/Chromium/Edge（`CHROME_PATH` 可指定）。说明：`file://`/本地 HTML 不能导出可编辑 PPTX，走本地预览的 `/api/export-editable-pptx` 或 CLI。
- 默认主题样机预览当前会给出清晰错误（补丁后），改为预览你的 deck。

## 更新

`git fetch upstream && git merge upstream/main`（或 rebase）；若改动覆盖了补丁文件，重新应用兜底；核对版本（源码 vs npm）与上游 issue 进展。

## Contributors 清理（2026-12-28）

- 仓库原 Initial commit a72305d 的作者是 Renhuai123（仓库创建时自动生成），导致仓库页侧栏 Contributors 出现 Renhuai123 王多鱼AI。
- 已重写历史：新根 a7277a9b（树与 a72305d 相同，作者 yunzhi6819）+ fork 提交 6eaaeed4（树与本地 8f43817 相同，父提交为新根，作者 yunzhi6819）；main=6eaaeed4。a72305d 不再在 main 历史中。
- 验证：/repos/.../contributors 与 /graphs/contributors 均仅 yunzhi6819-bot（2 commit）。
- 仓库页侧栏的 Contributors 列表仍缓存着旧数据（含 Renhuai123），后续文档提交用于触发刷新；刷新后应只显示 yunzhi6819-bot。
- 仓库已重命名为 yunzhi6819-bot/yunzhi-dashi-ppt-skill（原 Renhuai123-dashi-ppt-skill 已重定向到此）。
