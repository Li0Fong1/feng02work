# PR #6 交叉评审记录（本人贡献）

- 姓名：瞿凯峰　学号：202430194023　姓名拼音：QuKaifeng / GitHub `Li0Fong1`
- 评审对象：https://github.com/hunnuOpenSourceSoftware2026Group001/pi-hunnu-2026/pull/6
- 分支：`feat/guard-core`，PR 作者：GRAGEKUN
- 评审时间：2026-12-10
- 评审类型：Comment（不是 Approve，理由见下）

## 实际做了什么

1. 先把本地 `course-main` 上实践 3/4/5 的 5 项改动（2 个已跟踪文件 + 3 个未跟踪文件）用 `git stash push -u` 完整备份，工作区清空后才切分支，避免弄丢实验现场。
2. `git fetch origin feat/guard-core` → `git checkout feat/guard-core`，本地 HEAD `82fb98078ce82feb9c1ab6ff9cd732ddfe179d98`。
3. 按评审指引运行 `npx --prefix packages/coding-agent vitest --run test/guard-controller.test.ts`，真实通过：`Test Files 1 passed (1)`、`Tests 8 passed (8)`、退出码 0，原始输出见 `evidence/pr6-vitest-output.txt`。
4. 额外核对源码，不只是照抄模板：读了 `guard/index.ts`、`types.ts`、`path-rules.ts`、`command-rules.ts` 和测试文件，发现两个规则函数是占位实现。
5. 在 PR #6 页面提交了 Comment 类型的评审，全文见 `pr6-review-draft.md`，页面证据见 `evidence/pr6-review-comment.png`（`Li0Fong1 commented 1 minute ago`，Member 标签），评审前后 Conversation 计数 0 → 1、右侧出现我的头像（`evidence/pr6-review-context.png`）。
6. 切回 `course-main`、`git stash pop` 恢复全部实验改动，`git stash list` 为空，本机现场与评审前一致。

## 评审意见要点（不是照抄指引模板）

- 实测通过：8 项测试覆盖路径拦截+审计、bash/powershell 拦截、安全放行、`/guard on|off|status`、空日志与未知子命令、审计上限 50、grep 的 `glob`、缺字段类型收窄。
- 真实风险：`path-rules.ts` 的 `evaluatePathToolCall` 与 `command-rules.ts` 的 `evaluateCommandToolCall` 目前都是 `return { blocked: false }` 占位实现，TODO 注明留给任务 2/3；8 项测试通过是因为注入了 mock evaluator，**并不覆盖真实规则函数**。所以现在启用 guard 时，真实 `.env`、`auth.json`、`rm -rf` 并不会被拦。
- 建议：PR 描述/README 明确标注占位状态；任务 2/3 落地时补不注入 mock 的真实规则测试；`command-rules.ts` TODO 补 `head`/`tail`。
- 因此选择 **Comment 而非 Approve**——控制器层没问题，但功能规则尚未交付，Approve 会给人"已完成"的误导。指引模板里的 "LGTM" 我只当作格式参考，没有照抄结论。

## 本文件用途

实践 07 个人提交时，"贡献证据"一栏可引用本记录与 PR #6 上的评论链接：

- https://github.com/hunnuOpenSourceSoftware2026Group001/pi-hunnu-2026/pull/6#issuecomment-7578347963

该评论 ID `7578347963` 经 GitHub API 核实，作者 `Li0Fong1`，发布时间 `2026-12-10T07:14:08Z`（北京时间 15:14:08）。评审由本人账号真实发布，不是代他人操作。
