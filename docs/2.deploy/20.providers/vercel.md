# Vercel

> 将 Nitro 应用部署到 Vercel。

**预设：** `vercel`

:read-more{title="Vercel 框架支持" to="https://vercel.com/docs/frameworks"}

::note
与此提供商的集成支持[零配置](/deploy#zero-config-providers)。
::

## 入门指南

部署到 Vercel 具有以下功能以及其他特性：

- [预览部署](https://vercel.com/docs/deployments/environments)
- [流式计算](https://vercel.com/docs/fluid-compute)
- [可观测性](https://vercel.com/docs/observability)
- [Vercel 防火墙](https://vercel.com/docs/vercel-firewall)

在 [Vercel 文档](https://vercel.com/docs)中了解更多信息。

### 通过 Git 部署

Vercel 支持 Nitro 零配置部署。[立即将 Nitro 部署到 Vercel](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fvercel%2Fvercel%2Ftree%2Fmain%2Fexamples%2Fnitro)。

## API 路由

Nitro 顶层的 `/api` 目录与 Vercel 不兼容。请改用 `routes/api/` 目录。

## 运行时

:read-more{title="Vercel" to="https://vercel.com/docs/functions/runtimes/node-js/node-js-versions"}

Nitro 会按以下顺序检查各配置来源，以确定服务器函数的运行时：

1. Nitro 配置中的 `vercel.functions.runtime`。
2. `package.json` 中的 `engines`。`engines.node` 会选择符合版本范围的最新受支持 Node.js 版本，`engines.bun` 则选择 Bun。两者同时设置时，只有 `vercel.json` 也设置了 `bunVersion` 才会使用 Bun。如果 `engines.node` 未匹配到受支持的版本，Nitro 会记录警告并使用构建环境的 Node.js 主版本号（按第 4 步所述限制范围），即使构建时使用的是 Bun。
3. `vercel.json` 中的 `bunVersion`。
4. 执行构建的运行时：使用 Bun 构建时为 Bun，否则采用构建环境的 Node.js 主版本号，并限制在 Vercel 支持的版本范围内。

Vercel 支持 Node.js 22、24 和 26。在 Node.js 23 或 25 上构建时会使用下一个受支持版本；在更新版本上构建时会使用 `26`。

第 2、3 项遵循与 Vercel 相同的优先级。

```json [package.json]
{
  "engines": {
    "node": "24.x"
  }
}
```

## Bun 运行时

:read-more{title="Vercel" to="https://vercel.com/docs/functions/runtimes/bun"}

你可以通过在 `nitro.config` 中使用 `vercel.functions` 键指定运行时，从而使用 [Bun](https://bun.com) 替代 Node.js：

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  vercel: {
    functions: {
      runtime: "bun1.x"
    }
  }
})
```

另外，如果在 `package.json` 中指定 `engines.bun`，或在 `vercel.json` 中设置 `bunVersion`，Nitro 也会自动检测并使用 Bun：

```json [vercel.json]
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "bunVersion": "1.x"
}
```

如果 `package.json` 也设置了 `engines.node`，则除非同时设置 `engines.bun` 和 `bunVersion`，否则会使用 Node.js（参阅[运行时](#runtime)）。

Nitro 会优先使用 `engines.bun`，其次才使用 `bunVersion` 来选择 Bun 版本。要求 Bun 1.4 的版本范围（例如 `1.4.x`、`^1.4.0` 和 `>=1.4`）会选择 `bun1.4.x`。也允许使用较早次版本的范围（例如 `1.x` 或 `>=1`）会保留为 `bun1.x`，遵循 Vercel 对次版本的显式选择机制。无效或不受支持的范围会导致构建失败。

## 每条路由的函数配置

使用 `vercel.functionRules` 为特定路由覆盖[无服务器函数设置](https://vercel.com/docs/build-output-api/primitives#serverless-function-configuration)。每个键都是一个路由模式，其值是一个部分函数配置对象，会与基础的 `vercel.functions` 配置合并。

::note
路由配置中的数组属性（例如 `regions`）会替换基础配置中的数组，而不是与其合并。
::

当某些路由需要不同的资源限制、区域或功能（如 [Vercel Queues 触发器](https://vercel.com/docs/queues)）时，这非常有用。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  vercel: {
    functionRules: {
      "/api/heavy-computation": {
        maxDuration: 800,
        memory: 4096,
      },
      "/api/regional": {
        regions: ["lhr1", "cdg1"],
      },
      "/api/queues/process-order": {
        experimentalTriggers: [{ type: "queue/v2beta", topic: "orders" }],
      },
    },
  },
});
```

路由模式支持通过 [rou3](https://github.com/h3js/rou3) 匹配通配符（例如，`/api/slow/**` 匹配 `/api/slow/` 下的所有路由）。

### 从函数中排除文件

每条 `functionRules` 路由都会得到一份完整的服务端构建产物。使用 `excludeFiles` 可移除函数从不加载的大型依赖。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  vercel: {
    functions: {
      // Removed from the main function and every `functionRules` function
      excludeFiles: ["node_modules/@scope/native-binary-*/**"],
    },
    functionRules: {
      // Replaces the base value, so this function keeps every file
      "/api/agent": { maxDuration: "max", excludeFiles: [] },
    },
  },
});
```

- 模式匹配的是函数的构建产物（`index.mjs`、`_chunks/`、`node_modules/`），而非源码路径。
- `!pattern` 可以保留文件，指定目录名（例如 `node_modules/sharp`）会移除整个目录。
- 规则中的值会直接替换基础值，两者不会合并。
- 如果模式匹配到处理程序（`index.mjs`），构建会失败。如果没有匹配到任何文件，则会记录警告。
- 匹配时不会跟随符号链接。同时打包多个版本的包时，文件位于 `node_modules/.nf3/<name>@<version>/`，因此请同时匹配两种路径（例如 `node_modules/{,.nf3/}@scope/pkg{,@*}/**`）。
- 仅由已排除的包导入的依赖仍会保留。如需排除，请一并列出。

::warning
请确保函数在运行时绝不会加载已从该函数中排除的文件。
::

## [代理路由规则]{#proxy-route-rules}

Nitro 通过在构建时生成 [CDN 级别的重写规则](https://vercel.com/docs/rewrites)，自动优化 Vercel 上的 `proxy` 路由规则。这意味着匹配的请求将在边缘进行代理，而无需调用无服务器函数，从而降低延迟和成本。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  routeRules: {
    // Proxied at CDN level, no function invocation
    "/api/**": {
      proxy: "https://api.example.com/**",
    },
  },
});
```

### 何时应用 CDN 重写

当以下**所有**条件都为真时，代理规则会被卸载到 Vercel CDN 重写：

- 目标是**外部 URL**（以 `http://` 或 `https://` 开头）。
- 规则上没有设置高级 `ProxyOptions`。

通过 `proxy: false` 排除的路径不参与范围更广的 CDN 重写，由服务器函数处理。它们仍会应用范围更广的规则中的响应 `headers`，静态文件也不例外。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  routeRules: {
    "/api/**": { proxy: "https://api.example.com/**" },
    // Not proxied, served by Nitro
    "/api/me/**": { proxy: false },
  },
});
```

如果路由无法准确表达 `proxy: false` 的生效范围，范围更广的规则会保留为运行时代理。这包括规则只适用于特定方法（例如 `"GET /api/me/**"`），且仅覆盖较宽泛规则的一部分方法，或两条规则的路径有重叠但没有嵌套关系（例如 `/api/*/private` 和 `/api/v1/**`）。使用 `vercel_static` 时没有服务器函数，因此这些路径的所有方法都会从 CDN 重写中排除。

::warning
CDN 重写在任何 Nitro 代码执行前生效，中间件和路由处理程序都无法检查该请求。`proxy: false` 只决定哪些请求要走代理，上游服务仍需自行实施访问控制。Vercel 匹配原始请求路径，因此已排除路径的其他写法（例如用 `/api/%6De` 表示 `/api/me`）仍会被代理。详见[上游服务的职责](/docs/routing#upstream-responsibilities)。
::

### 回退到运行时代理

当代理规则使用了以下任何 `ProxyOptions` 时，Nitro 会将其保留为由无服务器函数处理的运行时代理：

- `headers`：对发往上游的请求使用自定义请求头
- `forwardHeaders` / `filterHeaders`：请求头过滤
- `fetchOptions`：自定义 fetch 选项
- `cookieDomainRewrite` / `cookiePathRewrite`：Cookie 操作
- `onResponse`：响应回调

::note
通过 `headers` 选项在路由规则上定义的响应头仍然会应用到 CDN 级别的重写。只有请求级别的 `ProxyOptions.headers`（发送到上游的）才需要运行时代理。
::

## 响应头

Nitro 会将路由规则的 `headers` 写入 Vercel 配置，使其同样适用于静态文件和 CDN 重写。使用 `headers: false` 重置响应头的路径会从范围更广的规则中排除。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  routeRules: {
    "/blog/**": { headers: { "cache-control": "public, s-maxage=3600" } },
    // Does not get the `cache-control` header of `/blog/**`
    "/blog/drafts/**": { headers: false },
  },
});
```

如果 `headers: false` 路径与某条规则的路径重叠但没有嵌套关系（例如 `/api/*/private` 和 `/api/v1/**`），同时匹配两者的路径也会从该规则中排除。这些路径中的静态文件和 CDN 重写不会获得该规则设置的响应头。如果它们需要 `content-security-policy` 等响应头，请优先使用嵌套路径。

::warning
Vercel 匹配原始请求路径，因此重置路径的其他写法（例如用 `/blog/%64rafts` 表示 `/blog/drafts`）仍会获得范围更广的规则设置的响应头。避免私有响应进入 CDN 缓存时，不能只依赖 `headers: false`。请仅在对所有人公开的路径上设置公开的 `cache-control`，切勿对 `/**` 设置该值。返回用户数据的处理程序应发送 `cache-control: private, no-store`。
::

## 定时任务（Cron 作业）

:read-more{title="Vercel 定时任务" to="https://vercel.com/docs/cron-jobs"}

Nitro 会在构建时自动将你的 [`scheduledTasks`](/docs/tasks#scheduled-tasks) 配置转换为 [Vercel Cron Jobs](https://vercel.com/docs/cron-jobs)。在 Nitro 配置中定义计划并进行部署。无需手动配置 `vercel.json` 中的 Cron。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  // Standalone Nitro scans `serverDir` for tasks (`server/tasks/`)
  serverDir: "./server",
  experimental: {
    tasks: true
  },
  scheduledTasks: {
    // Run `cms:update` every hour
    '0 * * * *': ['cms:update'],
    // Run `db:cleanup` every day at midnight
    '0 0 * * *': ['db:cleanup']
  }
})
```

### 安全化 Cron 作业端点

:read-more{title="保护 Cron 作业" to="https://vercel.com/docs/cron-jobs/manage-cron-jobs#securing-cron-jobs"}

要防止未经授权访问 Cron 处理程序，请在 Vercel 项目设置中设置 `CRON_SECRET` 环境变量。设置 `CRON_SECRET` 后，Nitro 会验证每次 Cron 调用中的 `Authorization` 请求头，并对不匹配的请求返回 `401`。

::warning
默认情况下不会设置 `CRON_SECRET`。与 [Vercel 自身的行为](https://vercel.com/docs/cron-jobs/manage-cron-jobs#securing-cron-jobs)一致，当缺少此变量时，Cron 端点（`/_vercel/cron`，可通过 [`vercel.cronHandlerRoute`](#other-preset-options) 配置）不会执行身份验证。任何知道该路由的人都可以通过 `x-vercel-cron-schedule` 请求头选择一个计划，并按需运行为其注册的任务。在 Vercel 上使用 `scheduledTasks` 时，请始终设置 `CRON_SECRET`。
::

### Vercel Schedules {#vercel-schedules}

:read-more{title="Vercel Schedules" to="https://vercel.com/docs/schedules"}

::warning
Vercel Schedules 处于测试阶段，必须先为 Vercel 团队启用。
::

你可以使用 [Vercel Schedules](https://vercel.com/docs/schedules) 而不是 Cron Jobs 来运行 `scheduledTasks`。任务和 `scheduledTasks` 配置保持不变。请在 Nitro 配置中启用此功能，或设置 `NITRO_VERCEL_SCHEDULES=private` 环境变量：

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  vercel: {
    schedules: "private",
  },
});
```

此功能有两种模式：

- **`"private"`**（推荐）：定时任务会调用私有的 `_vercel/tasks` 函数。该函数没有公共路由，只有 Vercel Schedules 可以调用，因此无需设置 `CRON_SECRET`。到达公共服务器的 `/_vercel/tasks` 请求会收到 `404`。若要配置函数（例如设置 `maxDuration`），请在 [`vercel.functionRules`](#per-route-function-configuration) 中使用 `/_vercel/tasks` 键。
- **`"public"`**：定时任务会像 Cron Jobs 一样，通过 `GET` 请求调用公共 cron 路由（`/_vercel/cron`，或 [`vercel.cronHandlerRoute`](#other-preset-options)）。如果你也会自行调用该路由，请使用此模式：与 Cron Jobs 一样，直接请求仍可使用，并且会继续检查 `CRON_SECRET`。请设置 `CRON_SECRET`，否则任何能够访问该路由的人都可以运行定时任务。

与 Cron Jobs 相比：

- 每个任务都有独立的定时配置，并以任务名称命名。Vercel 不允许的字符会替换为 `.`，因此 `db:cleanup` 会变成 `db.cleanup`。一个任务配置了多个 Cron 表达式时，每个表达式都会获得一个后缀。
- 每个任务都会在独立调用中运行，因此一个任务失败不会影响其他任务。
- 与 Cron Jobs 一样，`payload.scheduledTime` 是调用开始的时间。失败的调用不会重试。

#### 本地开发 {#local-development}

使用 `vercel dev` 时，本地 Schedules broker 会代替进程内调度器运行定时任务；`vercel schedules invoke <name> --local` 可按需运行单个任务。此功能要求 `nitro dev` 使用 Vercel 预设，因此请在 Nitro 配置中设置 `preset: "vercel"`（或设置 `NITRO_PRESET=vercel`）。否则，以及单独使用 `nitro dev` 时，定时任务仍会在进程内运行。

::note
与 `/_nitro/tasks` 一样，`vercel dev` 用于发现和运行定时任务的路由只接受本地请求。
::

## 队列

:read-more{title="Vercel 队列" to="https://vercel.com/docs/queues"}

Nitro 集成了 [Vercel Queues](https://vercel.com/docs/queues)，可用于异步处理消息。你可以在 Nitro 配置中定义队列主题，并通过 `vercel:queue` 运行时钩子处理传入消息。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  // 独立模式下，Nitro 会扫描 `serverDir` 中的路由和插件
  serverDir: "./server",
  vercel: {
    queues: {
      triggers: [
        // 仅需 `topic`
        { topic: "notifications" },
        { topic: "orders", retryAfterSeconds: 60, initialDelaySeconds: 5 },
      ],
    },
  },
});
```

### 处理消息

在 [Nitro 插件](/docs/plugins)中使用 `vercel:queue` 钩子来处理传入的队列消息：

```ts [server/plugins/queues.ts]
import { definePlugin } from "nitro";

export default definePlugin((nitroApp) => {
  nitroApp.hooks.hook("vercel:queue", ({ message, metadata, send }) => {
    console.log(`[${metadata.topicName}] Message ${metadata.messageId}:`, message);
  });
});
```

### 从队列消息中运行任务

你可以使用队列消息来触发 [Nitro 任务](/docs/tasks)：

```ts [server/plugins/queues.ts]
import { definePlugin } from "nitro";
import { runTask } from "nitro/task";

export default definePlugin((nitroApp) => {
  nitroApp.hooks.hook("vercel:queue", async ({ message, metadata }) => {
    if (metadata.topicName === "orders") {
      await runTask("orders:fulfill", { payload: message });
    }
  });
});
```

### 发送消息

直接使用 `@vercel/queue` 包向指定主题发送消息：

```ts [server/routes/api/orders.post.ts]
import { defineHandler } from "nitro";
import { send } from "@vercel/queue";

export default defineHandler(async (event) => {
  const order = await event.req.json();
  const { messageId } = await send("orders", order);
  return { messageId };
});
```

### 本地开发

队列可在 `nitro dev` 中运行：`send()` 会将消息直接发送到你的 `vercel:queue` 钩子，因此你无需部署即可进行迭代。先使用 `vercel link` 和 `vercel env pull` 拉取你的 Vercel 环境，以便 SDK 进行身份验证。

如果你的钩子抛出异常，消息会在本地重试。设置了 `retryAfterSeconds` 时，重试会遵循每个触发器中的该配置。

## 自定义构建输出配置

你可以在 `nitro.config` 中使用 `vercel` 键下的 `vercel.config` 提供额外的[构建输出配置](https://vercel.com/docs/build-output-api/v3)。它会与内置的自动生成配置合并。

## 静态 404 页面

默认情况下，如果请求没有匹配到文件或路由，就会调用服务器函数渲染 404 响应。如果站点大部分页面都已预渲染，可以改为提供静态的 `404.html`。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  vercel: {
    staticNotFound: true,
  },
  prerender: {
    routes: ["/404.html"],
  },
});
```

`404.html` 文件可以像上面那样通过预渲染生成，也可以来自公共目录。文件、路由和路由规则仍优先生效。

::important
未匹配的请求不再到达服务器，因此中间件不会为这些请求运行。如果渲染器还要提供未预渲染的页面，请在 [`ssrRoutes`](/config/features#ssrroutes) 中列出它们，否则访问这些页面时会返回静态 404 页面。
::

如果没有 `404.html` 或应用有[服务端入口](/docs/server-entry)来处理所有未匹配的请求，该选项会被忽略，并显示警告。如果为 `/**` 设置了 `isr` 路由规则，该选项同样不会生效。

## 公共资源缓存

不会回退的公共资源目录（任何非根 `baseURL` 的默认行为）会由 Vercel CDN 直接从文件系统提供，并使用根据目录 `maxAge` 生成的 `Cache-Control` 请求头。没有显式设置 `maxAge` 的目录会缓存一年，这是 Vercel 特有的默认值，为保持向后兼容而保留。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  publicAssets: [
    {
      baseURL: "build",
      dir: "public/build",
      maxAge: 3600,
    },
  ],
})
```

在此类基础路径下，如果请求不匹配任何文件，将返回带有 `Cache-Control: no-store` 的 `404`，而不会到达服务器函数。这与 Nitro 运行时的行为一致：在非回退基础路径下找不到资源时同样会返回 `404`，并可避免动态内容在资源 URL 下被提供，继而按照 `max-age` 的生命周期进行缓存。

设置 `maxAge: 0` 可选择退出一年的默认缓存时间。此时不会为该基础路径生成 `Cache-Control` 请求头：

```ts [nitro.config.ts]
export default defineConfig({
  publicAssets: [
    {
      baseURL: "build",
      dir: "public/build",
      maxAge: 0,
    },
  ],
})
```

针对该基础路径的 `cache-control` 路由规则优先级高于上述两项，因此可以使用自定义请求头提供目录内容：

```ts [nitro.config.ts]
export default defineConfig({
  routeRules: {
    "/build/**": { headers: { "cache-control": "no-cache" } },
  },
})
```

::note
回退目录不受影响，包括顶层的 `public/` 目录，该目录默认使用 `fallthrough: true`。其中缺失的文件仍会到达你的应用处理程序。
::

:read-more{to="/docs/assets"}

## 不可变静态文件

<!-- :read-more{title="Immutable static files" to="https://vercel.com/docs/skew-protection"} -->

客户端构建资源（例如 JS 和 CSS 分块）可以作为**不可变静态文件**输出。这些文件会从保留的 `/_vercel/immutable/` 路径提供，因此可以跨部署共享，即使更新后的部署不再引用它们也能继续解析，从而改善跨部署缓存。

此功能需要选择启用。可以通过 `vercel.immutableStaticFiles` 选项启用，也可以设置 `NITRO_VERCEL_IMMUTABLE_STATIC_FILES_ENABLED` 环境变量。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  vercel: {
    immutableStaticFiles: true
  }
})
```

启用后，Nitro 会在 `/_vercel/immutable/` 下输出基于内容寻址的构建资源。

::note
系统环境变量 [`VERCEL_HASH_SALT`](https://vercel.com/docs/environment-variables/system-environment-variables) 会计入生成的资源路径，从而提供轮换这些路径的方式。
::

::warning
不可变静态文件必须从保留的 `/_vercel/immutable/` 路径提供，因此在使用非根 `baseURL` 时不受支持。在这种情况下，Nitro 会跳过不可变输出，并在构建期间发出警告。
::

::note
此功能与 **Nitro + Vite** 集成开箱即用：Nitro 的 Vercel 预设会设置 `buildAssetsDir` 配置，Vite 插件会自动将其应用为客户端和服务器渲染构建的 `assetsDir`，因此所有生成的资源 URL 都会指向 `/_vercel/immutable/` 下。

客户端构建设置和框架必须自行应用 `nitro.options.buildAssetsDir`。将其用作客户端打包器的资源输出目录（基础路径），以便生成的资源 URL 输出到该路径下。否则，资源仍会输出到默认位置，不可变清单将无法匹配。
::

## 其他预设选项

Nitro 配置中的 `vercel` 键下提供了其他选项：

- `entryFormat`：Vercel Functions 的处理器格式。`"web"`（默认）或 `"node"`。`node` 格式支持与 Node.js 专属 API 的兼容性（例如 `req.runtime.node`）。
- `skewProtection`：设为 `false` 可禁用 Nitro 的 [skew protection](https://vercel.com/docs/skew-protection) 集成（当 Vercel 控制面板中启用 skew protection 时，默认开启）。
- `cronHandlerRoute`：与 `scheduledTasks` 一起使用的 Vercel cron 处理器端点路由路径（默认为 `"/_vercel/cron"`）。
- `schedules`（实验性）：使用 [Vercel Schedules](#vercel-schedules) 而不是 Cron Jobs 运行 `scheduledTasks`，可设为 `"private"` 或 `"public"`（默认为 `NITRO_VERCEL_SCHEDULES` 环境变量的值）。

## 按需增量静态再生成（ISR）

按需重新验证允许你随时清除 ISR 路由的缓存，而无需等待后台重新验证所使用的时间间隔。

::warning
不要在同一路由上同时使用 `isr` 和 `prerender` 路由规则。预渲染页面会在构建时作为静态文件写入，Vercel 会在到达 ISR 函数之前从文件系统提供这些页面，因此 `isr` 永远不会生效。需要在部署后重新生成时，请单独使用 `isr`。
::

要按需重新验证页面：

1. 创建一个环境变量来存储重新验证密钥
    - 你可以使用命令 `openssl rand -base64 32` 或[生成密钥](https://generate-secret.vercel.app/32)来生成随机值。

2. 更新你的配置：

    ```ts [nitro.config.ts]
    import { defineConfig } from "nitro";

    export default defineConfig({
      vercel: {
        config: {
          bypassToken: process.env.VERCEL_BYPASS_TOKEN
        }
      }
    })
    ```

3. 要按需重新验证 Prerender Function 的路径，请向该路径发起 GET 或 HEAD 请求，并在请求中添加 `x-prerender-revalidate: <bypassToken>` 请求头。当使用此请求头访问 Prerender Function 端点时，缓存会被重新验证，对该函数的下一次请求应返回新鲜响应。

### 通过路由规则进行细粒度 ISR 配置

默认情况下，查询参数会影响缓存键，但不会传递给路由处理程序。`allowQuery` 列出参数时，Nitro 也会启用 `passQuery`，使处理程序能够接收这些参数。

你可以向 `isr` 路由规则传递选项对象来配置缓存行为：

- `expiration`：缓存资源在通过调用无服务器函数重新生成之前的过期时间（以秒为单位）。将值设置为 `false`（或使用 `isr: true` 路由规则）表示永不过期。
- `group`：资源的组编号。具有相同组编号的预渲染资源会同时重新验证。
- `allowQuery`：独立缓存的查询字符串参数名称列表。
  - 如果为空数组，则不会将查询值纳入缓存因素。
  - 如果为 `undefined`，则每个不同的查询值都会独立缓存。
  - 对于通配符 `/**` 路由规则，始终会添加 `url`。
- `passQuery`：为 `true` 时，查询字符串会出现在传递给所调用函数的 `request` 参数中。`allowQuery` 过滤器仍然适用。`allowQuery` 为非空列表时，默认启用此选项，因此列出的参数会传递给处理程序。设置为 `false` 可退出此行为。
- `exposeErrBody`：为 `true` 时，无论状态码为何都会公开响应正文，包括错误状态码（默认值：`false`）。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  routeRules: {
    "/products/**": {
      isr: {
        allowQuery: ["q"],
        exposeErrBody: true
      },
    },
  },
});
```
