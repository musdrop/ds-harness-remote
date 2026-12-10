# Fork 维护手册

`@musdrop/ds-harness-remote` 是 [ds-harness-remote](https://github.com/liguobao/ds-harness-remote) 的 fork，增加跨设备模型借出和借用。功能使用说明见 [docs/model-sharing.md](docs/model-sharing.md)；版本和依赖以各 manifest 和锁文件为准。

## 分支结构

只有两个功能分支，互不依赖，各自跟随上游：

| 分支 | 用途 | 版本 |
| --- | --- | --- |
| `main` | 跟踪上游，不承载 fork 功能 | 随上游 |
| `feature/model-sharing` | 上游 PR 分支（**维护方主控**） | 随上游 |
| `private/features` | 与 `feature` 完全一致的镜像 | 随上游 |
| `release/musdrop` | 发布分支：`private` 之上叠加**一个**发布身份提交 | fork 版本 |

```text
upstream/main
  └── feature/model-sharing     PR（维护方主控；自用基线）
        └── private/features    镜像，不改内容
              └── release/musdrop   发布身份（单提交）
```

**不再有分叉实现。** 早期自用分支曾保留一套独立的图片补丁方案，维护方接受
包装通道后已合并回 PR，`private` 随之重建为 `feature` 的镜像。旧历史保存在
`archive/private-old` 与 `archive/release-old`。

`private` 与 `feature` 内容相同，作用是给 `release` 一个稳定的父节点：发布分支
只领先它一个提交，rebase 上游时也只重复这一个。

## 改动怎么流动

所有改动都先进 `feature`（也就是 PR），再同步到下游：

| 情况 | 做法 |
| --- | --- |
| 上游更新 | `feature` rebase `upstream/main`，再让 `private` 跟随、`release` 重放身份 |
| 修 bug 或改功能 | 直接在 `feature` 上提交，PR 与自用同时受益 |
| 维护方提交 | `git pull`，然后让 `private` 跟随 |

**`feature` 有外部提交者，改动前先 `git pull`，绝不强推。**


## 连接管理：per-host 连接池

早期实现有两套「当前连接」概念——`this.connected`（UI 选择的）与 `borrowHeld`
（借用流持有的）。任何只读其中一处的代码，在本该复用连接时会另拨一条，借出端
随即以 `CONNECTION_REPLACED` 关闭旧连接。三个已修复的 bug 都源于这个结构
（浏览目录打断回复、打开工作区打断回复、打开工作区报「已被取代」）。

上游 `865e1ca5` 引入了 per-host 连接池，与本 fork 早先自己写的
`PeerConnectionSlot` 是同一思路的两代实现，都在解决「同一 Host 只保留一条
连接、多方复用」。**已按「池优先」合并：保留上游实现，只补借用所需的
`borrow` 租约。**

```ts
interface PeerLeases {
  ui: boolean
  tools: number
  borrow: number   // 整个模型流期间持有
}
acquirePeerRemote(hostId, signal, { foreground, leaseKind: 'tool' | 'borrow' | 'none' })
```

- 三方从同一入口 acquire，拿到的必然是同一条物理连接
- 释放只减自己的租约，不影响别人
- 租约按**连接实例**记账，slot 被替换时旧租约不会误减新连接的计数
- 所有关闭与空闲回收判断统一走 `remoteLeaseHeld`，它把 `borrow` 算进去
- 连接空闲 45 秒且无任何租约时回收；网关只支持单连接时用 `legacyWaiters` 排队

**`borrow` 必须进每一次租约判断。** 它比一次性工具调用长得多——整个 stream 期间
持有——漏掉任何一处，借用流都会在空闲回收或登出时被误关，表现为回复中途断开。

**新增连接相关代码时，一律走连接池入口并声明用途，不要再引入第二个「当前连接」
字段。**


## 改动落到哪里

| 改动类型 | 落在 | 例子 |
| --- | --- | --- |
| 功能与修复 | `feature/model-sharing` | 图片交付、连接池租约、报错文案、文档 |
| 包名、版本、发布配置 | `release/musdrop` | 发布身份提交 |

`private` 不承载自己的改动，只作为 `release` 的父节点保持与 `feature` 一致。

## 日常开发流程

需求往往要迭代很多次，而各层的提交历史必须干净：**每一层只保留「一个需求 =
一个提交」**。所以开发在临时分支上进行，完成后压平并入对应层。

### 开发新需求

```bash
# 1. 从目标层切出开发分支
git checkout private/features               # 自用修复
git checkout -b dev/my-fix

# 2. 随便迭代，提交次数不限
git commit -m "试试"
git commit -m "再改改"

# 3. 验证
pnpm --filter './packages/plugin' run check
pnpm --filter './packages/plugin' exec vitest run tests/model-share.test.ts

# 4. 压平并入目标层
node ~/.dsh/fork-tools/merge-feature.mjs --onto private/features \
  --from dev/my-fix \
  --message "fix(model-share): 中文提交说明"

# 5. 确认无误后删掉开发分支
git branch -D dev/my-fix
```

`merge-feature.mjs` 会取净改动、在目标层生成**一个**提交，并依次把下游层
rebase 上去；任何一步失败都会把仓库恢复到执行前的状态。

先用 `--dry-run` 看它会改什么。脚本放在仓库之外（`~/.dsh/fork-tools/`），
因此不会出现在任何分支或 PR 里。

**注意**：该脚本会自动把 `feature` 纳入 downstream 链，但 `feature` 已由
维护方接管，rebase 必定冲突。对 `private` 层操作时优先手工处理下游，不要
让脚本去动 `feature`。

### 同步上游

两个功能分支**各自** rebase，互不依赖：

```bash
# 自用分支（你负责）
git checkout private/features
git fetch upstream
git rebase upstream/main
# 解决冲突并按仓库要求验证

git checkout release/musdrop
git reset --hard private/features        # 丢弃旧发布身份
git checkout <上一版发布身份提交> -- <发布身份文件清单>
pnpm install --lockfile-only
pnpm --filter './packages/plugin' run build
node scripts/verify-dsh-plugin.mjs
git commit -m "chore: 应用本 fork 的发布身份（x.y.z）"
```

**注意**：`reset --soft` 之后工作区仍留着旧文件，直接提交会把过时的上游文件
带进发布身份。必须先 `reset --hard` 掉到 `private`，再用 `git checkout <commit>
-- <文件>` 精确取回发布身份的那十几个文件。用 `git status` 核对文件数（应为
17 个左右，含 `FORK-MAINTENANCE.md`、六个 manifest、`pnpm-lock.yaml`、
`dist`、`scripts/verify-dsh-plugin.mjs`）。

PR 分支单独处理：

```bash
git checkout feature/model-sharing
git pull                                  # 绝不强推
```

它由维护方推进，你只在需要跟进时 pull，**不要**把它当作 `private` 的上游，
也不要 rebase 它。

每次同步后都要复核一遍：该分支的 `docs/`、注释是否仍描述它自己的实际行为。

### 升版本并发版

版本号只存在于 `release/musdrop`。六处声明加锁文件一起改：

```bash
git checkout release/musdrop
# package.json、packages/plugin/package.json、packages/plugin/dsh-plugin.json、
# dsh-plugin.json、packages/tui/package.json、packages/plugin/src/version.ts
pnpm install --lockfile-only
pnpm --filter './packages/plugin' run build
node scripts/verify-dsh-plugin.mjs
```

发布身份必须是 `release/musdrop` 上的**唯一**额外提交。若升版产生了新提交，用
`git reset --soft HEAD~2` 合并回那个提交，保持「领先 private 一个提交」。

自用修复若同时需要出现在发布分支，先把修复提交到 `private/features`，再把
`release/musdrop` 重放为「private + 发布身份」：

```bash
git checkout release/musdrop
git reset --soft private/features      # 保留发布身份的文件改动
git commit -m "chore: 应用本 fork 的发布身份（x.y.z）"
```

直接 cherry-pick 到 release 会引入版本号冲突，且让发布层领先两个提交。

## 连接问题的教训

早期在「另一条连接把人挤掉」上打过三次补丁：先修浏览目录、再修打开工作区、
又修「已被取代」，每次都在具体调用点补判断，所以每修一个又冒出下一个。后来
换成统一的连接所有权模型才从结构上消除，现在已并入上游的 per-host 连接池。

**遇到连接类问题时，先确认是不是又在某个调用点单独补了判断——补一个会漏三个。**

## 已知限制

- 跨设备图片共享依赖借出端在附件服务上装读图包装。锁定运行时
  `@deepseek-ai/dsh-llm@0.2.3-alpha.3` 没有请求级附件入口，只能这样交付；
  上游若提供 `GenerateOptions.attachments` 与 `supportsRequestAttachments`，
  包装即可整体移除（代码已保留该前向路径）。上游不接受外部 PR，需求需走
  Discussions。
- provider 拿到的是图片**原始尺寸**，不按路由 `target` 缩放或重编码。除非运行时
  提供内存 `deriveRequestImage`，否则超大图可能被 provider 侧拒绝。
- Windows 上有一批既有测试失败（`workspace-*`、`codex-domain`、`IdentityStore`
  等），与模型共享无关，以 Linux CI 为准。

## 验证清单

改动涉及插件或共享包时：

```bash
pnpm --filter './packages/**' -r build
pnpm --filter './packages/plugin' run check
pnpm --filter './packages/plugin' exec vitest run tests/model-share.test.ts \
  tests/model-share-control.test.ts tests/model-share-e2e.test.ts \
  tests/model-share-catalog.test.ts tests/model-share-cancellation.test.ts \
  tests/model-share-locked-runtime.test.ts tests/peer-slot-ownership.test.ts \
  tests/client-connection-pool.test.ts tests/client-runtime.test.ts
pnpm --filter './packages/protocol' exec vitest run
node scripts/verify-dsh-plugin.mjs
```

提交前确认 `git diff` 里没有无关修改或意外生成的产物；`dist` 只允许
`packages/plugin/dist/{index,client.github}.js`。全量插件测试在 Windows 上
会有一批与模型共享无关的既有失败，判断新引入的回归要用上游基线 worktree
逐条对照，不要凭失败数量。

## 提交消息

用中文，格式 `类型(范围): 简述`，类型沿用 Conventional Commits：

```text
feat(model-share): 支持跨设备图片附件
fix(plugin): 修复借用连接被远程工具替换
docs(model-share): 修正 offloaded 的语义说明
```

正文说明**为什么**这样改，避免只复述代码变更。

## 归档

重建分支前的旧历史保存在标签里，确认不再需要后可删除：

```bash
git tag -l 'archive/*'
git tag -d archive/pr-text archive/private-images archive/publish
git push origin --delete archive/pr-text archive/private-images archive/publish
```
