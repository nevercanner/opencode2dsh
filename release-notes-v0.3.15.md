# v0.3.15 — 委派无结论修复（fork 发布）

## 病灶

`@opencode2dsh/dsh-plugin` 的委派轮次（delegate）里，若模型只输出了 reasoning、没有最终答案，也没有发起宿主工具调用，该轮会静默停止——或者把 reasoning 文本当成答案直接呈现给用户。宿主侧看到的是「子会话卡住」，用户看到的是「答案其实是思考过程」。

对应源码：`packages/plugin/src/adapter/delegate.ts`（本 fork 的 `fix/reasoning-only-nudge` 分支，`master..fix/reasoning-only-nudge` = delegate.ts +124/-52、delegate.test.ts +51）。

## 用户会看到什么症状

- 委派子会话「转圈不动」，没有任何输出；
- 或最后一段显示的是模型的思考链而非结论，无法判断任务是否已完成。

## 改了什么

- reasoning-only 轮次在**同会话内** nudge（最多 2 次），直到产出最终答案或宿主工具调用；
- 仍无结论时抛出 `DelegateError`，错误码 `no_conclusion`；
- 流结束时上报 error / `NO_CONCLUSION` 状态，不再伪装成正常停止；
- 包版本 0.3.14 → 0.3.15；本次发布把已构建的 `lib/` 产物与 `dist/opencode2dsh-dsh-plugin-0.3.15.tgz` 一并入仓，供无 npm 权限的环境直接取用（GitHub Release 资产上传在本机被代理阻断，故走 raw 链接）。

## 怎么验证

- `packages/plugin` 下 `npm install --omit=dev` 后 `npm test` → **434 pass / 0 fail**（含本版本新增的两条：`a reasoning-only turn is nudged in the same session until a final answer arrives`、`repeated reasoning-only turns fail honestly with no_conclusion (never a fake stop)`）；
- 独立等价物：`nevercanner/opencode2dsh-reasoning-fix` 的 `node contract.test.mjs` → `isolated host-mediated tool contract: PASS` + `conclusion nudging: PASS`；`node regression.test.mjs` → `reasoning fallback + marker + no-conclusion regression: PASS`；
- 打包校验：`npm pack --ignore-scripts` 产出 20 files / 184.0 kB，shasum `4181369730bd6f83bd7b946c5d18f7167d762538`。

## 怎么装

- 直接下载 tarball：https://raw.githubusercontent.com/nevercanner/opencode2dsh/v0.3.15/dist/opencode2dsh-dsh-plugin-0.3.15.tgz
- 或从源码构建：`git clone https://github.com/nevercanner/opencode2dsh.git && cd opencode2dsh && git checkout v0.3.15 && cd packages/plugin && npm install && npm run build`；
- 只想打补丁到既有基线：`opencode2dsh-reasoning-fix` 仓内的 `opencode2dsh-reasoning-fix.patch` 可直接 `git apply`；
- 宿主侧依赖声明仍为 npm 包名 `@opencode2dsh/dsh-plugin`（本版本 0.3.15 尚未发布到 npm 公共 registry，需要本地 tarball 时用上面第一个链接）。
