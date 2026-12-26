# Zephyr Cloud

> 将 Nitro 应用部署到 [Zephyr Cloud](https://zephyr-cloud.io)。

**预设：** `zephyr`

:read-more{title="Zephyr Cloud 文档" to="https://docs.zephyr-cloud.io"}

对于大多数 Zephyr 特定主题，例如 BYOC、云集成、环境和 CI/CD 认证，请参阅 [Zephyr Cloud 文档](https://docs.zephyr-cloud.io)。

::note
Zephyr 与大多数 Nitro 部署提供商有所不同。它不是直接面向单一托管供应商，而是作为部署控制平面，运行在 Zephyr 管理的基础设施或你自己的云集成之上。
::

## BYOC 模式

Zephyr 支持 BYOC（自带云）模式。在 Zephyr 的架构中，控制平面由 Zephyr 管理，而数据平面（工作进程和存储）则运行在你的云账户中。

当前支持的提供商列表请参阅 [Zephyr BYOC 文档](https://docs.zephyr-cloud.io/cloud)。

::important
目前，部署 Nitro 服务器仅支持 Zephyr 默认的托管式 Cloudflare 集成。最新支持情况请参阅 [Zephyr Nitro 文档](https://docs.zephyr-cloud.io/meta-frameworks/nitro)。
::

## 使用 Nitro CLI 部署

使用 Nitro 的部署命令，一键完成构建并上传应用到 Zephyr：

```bash
npx nitro deploy --preset zephyr
```

Nitro 会使用 `zephyr-agent` 上传生成的输出。如果缺少 `zephyr-agent`，Nitro 会提示在本地安装。CI 中请将其添加到依赖中（或启用 [`deps.install`](/config/build#deps)）。

## 构建时部署

对于 Zephyr，推荐的工作流程是在 `nitro build` 期间进行部署，并将构建视为主要部署步骤。

如果你的 CI 流水线已经运行 `nitro build`，请在构建步骤期间启用部署：

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  preset: "zephyr",
  zephyr: {
    deployOnBuild: true,
  },
});
```

这样你正常的构建命令就足够了：

:pm-run{script="build"}

构建完成后，Nitro 会将生成的输出上传到 Zephyr，部署到边缘节点，并打印部署 URL：

```txt
◐ Building [Nitro] (preset: zephyr, compatibility: YYYY-MM-DD)
...
ZEPHYR   Uploaded local snapshot in 110ms
ZEPHYR   Deployed to Zephyr's edge in 700ms.
ZEPHYR
ZEPHYR   https://my-app.zephyrcloud.app
```

## CI 认证

Zephyr 的非交互式部署需要令牌。请在 Zephyr Cloud 的 **Settings → Tokens → CI Tokens** 下创建组织级 [CI 令牌](https://docs.zephyr-cloud.io/features/ci-tokens)，在 CI 平台中将其保存为名为 `ZEPHYR_CI_TOKEN` 的密钥，再通过 `ZE_CI_TOKEN` 环境变量传入。下面的示例将它与 `zephyr.deployOnBuild` 结合使用。

```yaml [.github/workflows/deploy.yml]
name: Deploy with Zephyr

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      ZE_CI_TOKEN: ${{ secrets.ZEPHYR_CI_TOKEN }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: "24"
      - run: npm ci
      - run: npm run build
```

GitHub Actions、GitLab CI/CD 和 EAS Build 均支持 CI 令牌。在 GitHub 和 GitLab 上，部署归属于触发流水线的人员，该人员需要[关联 Git 提供商账号](https://docs.zephyr-cloud.io/features/git-providers)。由机器人（例如 Renovate）触发的运行由 CI 令牌的创建者授权，创建者必须是 Zephyr 组织的活跃成员。在 EAS Build 上，部署归属于提交的作者或提交者邮箱，该邮箱也必须属于活跃成员。

::note
个人令牌（`ZE_SECRET_TOKEN`）和服务器令牌（`ZE_SERVER_TOKEN`）仍然可用，但 Zephyr 计划逐步停止将它们用于部署。`ZE_SECRET_TOKEN` 的优先级高于 `ZE_CI_TOKEN`，因此请在[迁移到 CI 令牌](https://docs.zephyr-cloud.io/migrations/ci-token-migration)时将其移除。
::

## 选项

### `zephyr.deployOnBuild`

在使用 `zephyr` 预设时，在 `nitro build` 期间部署到 Zephyr。

- 默认值：`false`
