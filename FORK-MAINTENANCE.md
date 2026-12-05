# Fork 维护手册

`@musdrop/ds-harness-remote` 是 [ds-harness-remote](https://github.com/liguobao/ds-harness-remote) 的 fork，增加跨设备模型借出和借用。功能使用说明见 [docs/model-sharing.md](docs/model-sharing.md)；版本和依赖以各 manifest 和锁文件为准。

## 分支与开发流程

| 分支 | 用途 |
| --- | --- |
| `main` | 跟踪上游基线，不承载 fork 功能开发 |
| `feature/model-sharing` | 功能开发与上游 PR；保留上游包名和发布配置 |
| `publish/musdrop` | 仅叠加发布身份的单提交分支，供个人 npm 发布与实机测试 |

所有功能、修复、协议、测试和文档一律先在 `feature/model-sharing` 开发并验证。发布分支不再承载功能历史：它以功能分支为基础，只在其上叠加**一个**「发布身份」提交，包含包名、版本、npm 发布配置、自更新身份、构建入口的包名替换和 `dist` 产物。

这样发布分支与功能分支之间永远只差这一个提交，同步上游时不需要合并两条完整历史：

```bash
git checkout feature/model-sharing
git fetch upstream --tags
git rebase upstream/main
# 解决冲突并完成仓库要求的验证

git checkout publish/musdrop
git rebase feature/model-sharing
# 仅解决这一个发布身份提交的冲突，重建产物后核对
```

不要把发布分支合并回 PR 分支，也不要在发布分支上直接开发功能：任何功能改动都要回到 `feature/model-sharing`，再通过 rebase 带下来。

发布分支保留 npm 包名 `@musdrop/ds-harness-remote`，插件 ID、Cordis 实例 ID、设置命名空间和身份目录继续沿用上游，以继承原版配置。同一 profile 中 fork 与上游插件是替换关系。

## 同步上游

在功能分支吸收上游改动，发布分支只做 rebase。发布身份提交里的包名替换一旦与上游改动撞车，以上游功能为准、只把包名改回 fork 名。

```bash
git checkout feature/model-sharing
git rebase upstream/main
# 解决冲突并验证；已经推送的分支按需使用 --force-with-lease
git checkout publish/musdrop
git rebase feature/model-sharing
```

源码或共享包改动后，按 [AGENTS.md](AGENTS.md) 和 [CONTRIBUTING.zh.md](CONTRIBUTING.zh.md) 执行构建、检查和测试；重新生成并提交 `packages/plugin/dist/index.js` 和 `packages/plugin/dist/client.github.js`，核对最终生产构建无产物差异。实机测试结果不替代仓库门禁。

## 发布

仅在 `packages/plugin` 发布，不在仓库根目录发布。发布前确认各处版本及锁文件一致、工作区和打包产物已验证；发布需要 npm 认证及可能的 2FA。

```bash
git checkout publish/musdrop
cd packages/plugin
npm publish
```

上游 PR 使用 `musdrop/ds-harness-remote:feature/model-sharing` 对 `liguobao/ds-harness-remote:main`，PR 中不包含作用域包名或个人发布配置。
