# 实践课 7：本人负责的 guard 路径规则任务（组员 2）

- 姓名：瞿凯峰　学号：202430194023　姓名拼音：QuKaifeng / GitHub `Li0Fong1`
- 小组：`hunnuOpenSourceSoftware2026Group001/pi-hunnu-2026`
- 任务 Issue：https://github.com/hunnuOpenSourceSoftware2026Group001/pi-hunnu-2026/issues/3 （标题与看板为"路径规则"，正文误写成命令规则，已在 PR 中指出）
- 本人 PR：https://github.com/hunnuOpenSourceSoftware2026Group001/pi-hunnu-2026/pull/7 （Open，`31b1090`，`feat/guard-path-rules` → `main`，mergeable）
- 分支：`feat/guard-path-rules`，提交 `31b1090af4ba3c9e3c2499ff64b7ee03d6ddb247`
- 日期：2026-12-10

## 我负责了什么

只改任务包指定的两个文件：

1. `packages/coding-agent/src/extensions/guard/path-rules.ts`：把占位实现 `return { blocked: false }` 换成真实的 `evaluatePathToolCall`：
   - 仅用 Node 内置 `node:path`，无新增依赖；相对导入保留 `.ts` 后缀。
   - Windows 反斜杠统一成 `/`，`path.resolve(cwd, rawPath)` 吸收 `../`，小写化后按 basename 判定。
   - 白名单优先：`.env.example/.sample/.template`（不区分大小写）与普通文件（如 `packages/env/package.json`、`src/env.ts`）放行，不因目录名含 env 误杀。
   - 拦截 `.env` / `.env.*` / `.env*` glob → `sensitive-env`；`auth.json`（含 `~/.pi/agent/auth.json`）→ `sensitive-auth`；`id_rsa`、`id_ed25519`、`*.pem`、`*.key` → `sensitive-key`。
2. 新建 `packages/coding-agent/test/guard-path-rules.test.ts`（Vitest），按 TDD 覆盖任务包全部拦截/放行项，含 `.\.ENV.test`、`../pi-hunnu-2026/.env.test`、`C:\Users\demo\.pi\agent\auth.json`、`**/.env.*` 等边界。

## 实测结果（真实命令输出，见 evidence/pr-path-rules-tests.txt）

- TDD 红灯：实现前 `npx --prefix packages/coding-agent vitest --run test/guard-path-rules.test.ts` → `Test Files 1 failed (1)`、`Tests 4 failed | 2 passed (6)`，证明测试确实测到待实现行为。
- 实现后：`npx --prefix packages/coding-agent vitest --run test/guard-path-rules.test.ts test/guard-controller.test.ts` → **Test Files 2 passed (2)、Tests 14 passed (14)**、退出码 0（我新增 6 项 + 组长控制器 8 项）。
- `npm run check:ts-imports` 未通过：`ERR_MODULE_NOT_FOUND: typescript/unstable/ast`（本机 Node v22.23.4）。**切到干净 `origin/main`（09d1cce）跑同一命令同样失败**，属基线/本机环境问题。
- `npm --prefix packages/coding-agent run build` 与 `npm run build:offline` 未通过：分别为 `pi-tui/pi-ai` 缺少导出、`chord` 包 TS 类型错误；**同样在干净 main 上复现**，与本 PR 改动无关。这三条我都写进了 PR 正文，没有隐瞒。

## 协作动作

- 分支从最新 `main`（09d1cce）切出，未直接改 main、未碰其他组员的文件（`types.ts`、`index.ts`、`command-rules.ts` 均未改）。
- PR 正文写了 `Closes #3` 与 `Refs #1`（需求 Issue），审查人按任务包选了组长/组员。
- Issue #3 的看板 Status 已由 GitHub 自动化更新为 **In review**（未经我手动拖拽；我在 Issue 页面核实了标题下绿色 `In review` 标签与右侧 Projects 字段）。
- 本地现场保护：动手前把 `course-main` 上实践 3/4/5 的 5 项改动 stash 备份，完成后切回并 `git stash pop` 恢复，stash 已清空，实验改动完好。

## 实践 07 个人提交可用材料

- 贡献证据：本人 PR #7 链接、本文件、evidence 下测试输出。
- 交叉评审贡献（另一份）：`../practice-07/pr6-review-record.md`，PR #6 上我以 Comment 留下实测与评审意见（issuecomment-7578347963）。
