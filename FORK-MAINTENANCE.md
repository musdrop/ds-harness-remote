# Fork 维护手册

`@musdrop/ds-harness-remote` 是 [ds-harness-remote](https://github.com/liguobao/ds-harness-remote) 的 fork，增加跨设备模型借出和借用。功能使用说明见 [docs/model-sharing.md](docs/model-sharing.md)；版本和依赖以各 manifest 和锁文件为准。

## 分支结构

只有两个功能分支，互不依赖，各自跟随上游：

| 分支 | 用途 | 版本 |
| --- | --- | --- |
| `main` | 跟踪上游，不承载 fork 功能 | 随上游 |
| `feature/model-sharing` | 上游 PR 分支（**维护方主控**） | 随上游 |
| `private/features` | 自用实现（**只你维护**） | 随上游 |
| `release/musdrop` | 发布分支：`private` 之上叠加**一个**发布身份提交 | fork 版本 |

```text
upstream/main
  ├── feature/model-sharing     PR（维护方推进，你只 pull）
  └── private/features          自用
        └── release/musdrop     发布身份（单提交）
```

两者在 `abad023f` 处分叉：那是你最后一个进 PR 的提交。之后维护方重写了
图片链路，你继续在自用方向修。**它们不是同一个产品的两个版本，不要试图
让它们保持同步。**

| 分支 | 图片实现 |
| --- | --- |
| `private` / `release` | 内存登记表，借出端按 `streamId` 服务 provider，**可用** |
| `feature` | 请求级 `options.attachments` + `supportsRequestAttachments` 探测，**不可用** |

`feature` 侧的图片被上游依赖阻塞：锁定运行时
`@deepseek-ai/dsh-llm@0.2.3-alpha.3` 没有请求级附件接口，`attach` 与带图
`open` 一律以 `UNSUPPORTED_CONTENT` fail-closed。维护方明确禁止用全局
monkey patch 绕过，因此**该分支在合并前不会有可用的图片共享**。

## 改动怎么流动

这是唯一需要你判断的地方。三条规定：

| 情况 | 做法 |
| --- | --- |
| 上游更新 | `feature` 和 `private` **各自** `git rebase upstream/main`，互不影响 |
| 自用修复也想进 PR | 在 `feature` 上**重做**该修改，不要 cherry-pick |
| 想用 PR 上的改进 | 涉及图片链路就放弃；不涉及可以直接 cherry-pick |

为什么不能 cherry-pick 到 `feature`：两边图片实现不同，同一个修复落点不同，
cherry-pick 必然冲突，解完也不是维护方想要的形态。**宁可重写**。

连接管理已经统一：`private` 也用维护者的 `PeerConnectionSlot`（见下节），所以
连接、取消、目录同步这些共性链路上的改动，两边形态一致，cherry-pick 大多可行；
图片链路仍然不可互抄。

## 连接管理：PeerConnectionSlot

早期实现有两套「当前连接」概念——`this.connected`（UI 选择的）与 `borrowHeld`
（借用流持有的）。任何只读其中一处的代码，在本该复用连接时会另拨一条，借出端
随即以 `CONNECTION_REPLACED` 关闭旧连接。三个已修复的 bug 都源于这个结构
（浏览目录打断回复、打开工作区打断回复、打开工作区报「已被取代」）。

现在统一为：**同一 Host 一个 slot，`ui` / `borrow` / `tools` 三方各自持引用计数
租约**。

```ts
interface PeerConnectionSlot {
  remote?: ConnectedRemote
  dial?: PeerDialAttempt
  leases: Map<ConnectedRemote, PeerLeases>   // 按连接实例记账
}
acquirePeerSlot(hostId, 'ui' | 'borrow' | 'tools', signal)
```

- 三方从同一入口 acquire，拿到的必然是同一条物理连接
- 释放只减自己的租约，不影响别人
- 租约按**连接实例**记账，slot 被替换时旧租约不会误减新连接的计数
- 断线只清理关闭的那个实例

**新增连接相关代码时，一律走 `acquirePeerSlot` 并声明用途，不要再引入第二个
「当前连接」字段。**

**判断「要不要提给 PR」的标准**：这个 bug 是否也会出现在维护方的实现里？

- 会（例如连接所有权、取消链路、设置页）→ 值得提
- 不会（只在自用实现里存在，例如内存登记表的细节）→ 不提

## 改动落到哪里

| 改动类型 | 落在 | 例子 |
| --- | --- | --- |
| 上游 PR 的实现 | `feature/model-sharing` | 请求级附件隔离、`PeerConnectionSlot` 连接收敛 |
| 自用实现 | `private/features` | 内存登记表图片、工作区连接修复 |
| 包名、版本、发布配置 | `release/musdrop` | 发布身份提交 |

`private/features` 是**累加层**：每加一个自用修复就在它上面多一个提交，这样
发布分支始终只领先它一个提交。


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

## 自用层的提交

`private/features` 相对上游有 10 个提交：前 7 个与 PR 分支共享（协议、核心逻辑、
运行时接入、设置页、测试、图片附件、连接所有权修复），之后是自用方向：

| 提交 | 内容 |
| --- | --- |
| `e01ec1eb` | 浏览目录与列工作区会另拨连接，打断借用回复 |
| `6b096540` | 打开/创建远程、CodeX、Cursor 工作区同样打断回复 |
| `38ad6736` | 借用期间打开工作区报「已被取代或关闭」 |
| `b26e686e` | 用 `PeerConnectionSlot` 取代连接双轨，前两个修复随之被重构吸收 |

前三个是同一个结构性问题的三次补丁，第四个才从根上解决：`b26e686e` 之后，
`borrowHeld` 与 `ensureConnected` 的借用分支都不再存在，全部走 `acquirePeerSlot`。

**教训**：遇到「另一条连接把人挤掉」这类问题，先看是不是又在某个调用点单独
补了判断。补一个漏三个——这次就是先修目录、再修工作区、又修「已被取代」，
三次都治标。
## 已知限制

- 自用构建的图片共享依赖借出端在内存中保留字节并服务 provider。若后续把
  `private` 对齐到 `feature` 的请求级方案，图片会变成 fail-closed，直到上游
  `deepseek-harness` 提供请求级附件接口。上游不接受外部 PR，需求需走
  Discussions。
- `release/musdrop` 与 `feature/model-sharing` 的代码在图片链路上已分叉，
  两者的测试不能互相套用。

## 验证清单

改动涉及插件或共享包时：

```bash
pnpm --filter './packages/**' -r build
pnpm --filter './packages/plugin' run check
pnpm --filter './packages/plugin' exec vitest run tests/model-share.test.ts tests/model-share-control.test.ts
pnpm --filter './packages/protocol' exec vitest run
node scripts/verify-dsh-plugin.mjs
```

提交前确认 `git diff` 里没有无关修改或意外生成的产物；`dist` 只允许
`packages/plugin/dist/{index,client.github}.js`。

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
