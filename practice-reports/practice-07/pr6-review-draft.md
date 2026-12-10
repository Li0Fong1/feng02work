已拉取 `feat/guard-core` 分支（本地 HEAD `82fb98078ce82feb9c1ab6ff9cd732ddfe179d98`）实测：

**单测结果**（Windows，Node v24.21.0）：
- 命令：`npx --prefix packages/coding-agent vitest --run test/guard-controller.test.ts`
- 原始输出：`RUN v4.1.9` → `✓ packages/coding-agent/test/guard-controller.test.ts (8 tests) 11ms` → `Test Files 1 passed (1)` / `Tests 8 passed (8)` / `Duration 729ms`，退出码 0。8 项覆盖：路径拦截+审计、bash/powershell 拦截、安全调用放行、`/guard on|off|status`、空日志与未知子命令、审计上限 50、grep 的 `glob` 检查、缺字段的类型收窄——控制器层与命令注册逻辑确实清晰。

**核对源码后发现的一点风险（请作者确认）**：
- `src/extensions/guard/path-rules.ts` 的 `evaluatePathToolCall` 与 `src/extensions/guard/command-rules.ts` 的 `evaluateCommandToolCall` **目前都是占位实现，直接 `return { blocked: false }`**，TODO 写着留给任务 2 / 任务 3。测试中 8 项通过是因为注入了 `createMockHarness` 的 evaluator，**并不覆盖这两个真实规则函数**。
- 因此现在包内启用 guard 扩展时，真实 `.env`、`auth.json`、`rm -rf` 等并不会被拦住；PR 描述里「敏感文件路径拦截」若理解为已交付，会和实际有差距。

**建议（不阻塞本 PR）**：
1. 在 PR 描述或 README 里明确标注这两个规则函数为占位、待后续任务实现，避免验收时误判为已完成。
2. 任务 2 / 3 落地时补一组针对真实 `path-rules.ts`、`command-rules.ts` 的测试（不注入 mock），再验证 `grep` 的 `glob` 分支和 `head`/`tail` 读取敏感文件的场景。
3. `command-rules.ts` 的 TODO 注释可顺手补上 `head`/`tail`；`extensions/index.ts` 注册项是否需要在注释里列出 `/guard`，按小组习惯定。

结论：控制器层测试通过、接入方式清楚；真实规则尚未实现，建议以 Comment 记录、按任务 2/3 继续补齐后再做整体验收。
