# Cloudflare

> 将 Nitro 应用部署到 Cloudflare。

## Cloudflare Workers

**预设：** `cloudflare_module`

:read-more{title="Cloudflare Workers" to="https://developers.cloudflare.com/workers/"}

::note
通过与该提供商的集成支持 [workers builds (beta)](https://developers.cloudflare.com/workers/ci-cd/builds/)，可以实现[零配置](/deploy#zero-config-providers)。
::

下面展示了用于将 Nitro 应用部署到 Cloudflare Workers 的示例 `nitro.config.ts` 文件。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
    preset: "cloudflare_module"
})
```

### 本地预览

你可以使用 [Wrangler](https://github.com/cloudflare/workers-sdk/tree/main/packages/wrangler) 在本地预览你的应用：

:pm-run{script="build"}

:pm-x{command="wrangler dev"}

### 手动部署

构建应用后，你可以使用 Wrangler 手动部署。

首先确保你已登录到你的 Cloudflare 账户：

:pm-x{command="wrangler login"}

然后你可以使用以下命令部署应用：

:pm-x{command="wrangler deploy"}

::note
Nitro 只从项目根目录读取 Wrangler 配置文件（`wrangler.json`、`wrangler.jsonc` 或 `wrangler.toml`），不会读取父目录。如果 monorepo 的父目录中存在其他 Worker 的配置，`wrangler deploy` 会拒绝运行。请使用 `nitro deploy` 或 `wrangler deploy --config .output/server/wrangler.json`。`nitro preview` 也可使用，但只有项目根目录中存在自己的 Wrangler 配置文件时才会加载 `.dev.vars`。
::

### 静态资源响应头

[`routeRules`](/docs/routing#route-rules) 中的响应头也会写入静态资源的 `_headers` 文件。Cloudflare 会合并所有匹配同一文件的规则所设置的值，因此更具体的规则会先移除相应响应头（`! name`），再设置新值。

部署后，Workers 会按路径的字母顺序应用规则。如果一条规则排在范围更广的规则前面，例如 `/` 排在 `/**` 之前，或 `/p/0.txt` 排在 `/p/:name` 之前，就无法替换后者为静态资源设置的响应头。同时匹配两条规则的文件会得到合并后的值。如果还有一条范围更广的规则设置了相同的响应头，前一条宽泛规则匹配的其他文件也会得到合并后的值。浏览器会忽略具有多个值的 `Cross-Origin-Resource-Policy`、`Cross-Origin-Opener-Policy` 和 `Cross-Origin-Embedder-Policy` 响应头，因此这些响应头以最后执行的规则（范围更广的那条）为准。如果排在前面的规则来自您自己的 `_headers` 文件，情况也相同。Nitro 会在构建时发出警告。

您自己的 `_headers` 规则写在自动生成的规则之后，其值会合并到匹配文件的响应头中。若要替换生成的值，请先在规则中移除该响应头（`! name`）。

### 运行时钩子

你可以使用下面的[运行时钩子](/docs/plugins#nitro-runtime-hooks)来扩展 [Worker 处理程序](https://developers.cloudflare.com/workers/runtime-apis/handlers/)。

:read-more{to="/docs/plugins#nitro-runtime-hooks"}

- [`cloudflare:scheduled`](https://developers.cloudflare.com/workers/runtime-apis/handlers/scheduled/)
- [`cloudflare:email`](https://developers.cloudflare.com/email-routing/email-workers/runtime-api/)
- [`cloudflare:queue`](https://developers.cloudflare.com/queues/configuration/javascript-apis/#consumer)
- [`cloudflare:tail`](https://developers.cloudflare.com/workers/runtime-apis/handlers/tail/)
- `cloudflare:trace`
- `cloudflare:durable:init`（参见[使用 Durable Objects 的 WebSocket](#websockets-with-durable-objects)）
- [`cloudflare:durable:alarm`](https://developers.cloudflare.com/durable-objects/api/alarms/)（参见[使用 Durable Objects 的 WebSocket](#websockets-with-durable-objects)）

::note
`cloudflare:queue` 钩子通过 `batch` 接收消息批次，`cloudflare:email` 钩子通过 `message` 接收传入的消息。
::

### Durable Objects

从 [`server.ts`](/docs/server-entry) 文件导出 Durable Object 类。它们在部署后的 Worker 和本地开发环境（包括 Vite）中都可用。也可以在其他文件中定义这些类，再从此处重新导出。

```ts [server.ts]
import { DurableObject } from "cloudflare:workers";

export class Counter extends DurableObject {
  async fetch() {
    const count = (await this.ctx.storage.get<number>("count")) || 0;
    await this.ctx.storage.put("count", count + 1);
    return Response.json({ count: count + 1 });
  }
}

export default {
  fetch() {},
};
```

::note
`server.ts` 必须包含默认导出。如果该文件仅用于导出 Durable Objects，请保留上面的空 `fetch` 处理器，以便请求继续交由你的路由处理。
::

在 Wrangler 配置中声明绑定和 Durable Object 导出：

```json [wrangler.json]
{
  "durable_objects": {
    "bindings": [{ "name": "COUNTER", "class_name": "Counter" }]
  },
  "exports": {
    "Counter": { "type": "durable-object", "storage": "sqlite" }
  }
}
```

在 Nitro 处理器中访问该绑定：

```ts [routes/counter.ts]
import { defineHandler } from "nitro";

export default defineHandler((event) => {
  const { COUNTER } = event.req.runtime!.cloudflare!.env;
  return COUNTER.get(COUNTER.idFromName("default")).fetch(event.req);
});
```

使用 Wrangler 环境时，请在所选环境中声明绑定和导出。本地 Durable Object 状态会保存在 `.wrangler/state/v3` 中，包括开发服务器重新加载前后的状态。

在开发环境中，Durable Objects 会与路由共享模块状态，并在开发服务器不重启的情况下应用代码更改。新增的类或未在 Wrangler 配置中声明的类会触发警告。

如需使用 `Counter` 类为 `COUNTER` 绑定添加类型，请参阅[绑定类型](#typing-bindings)。

### 额外导出

Workflows 或 `WorkerEntrypoint` 等其他类也以相同方式从 `server.ts` 导出：

```ts [server.ts]
import {
  WorkerEntrypoint,
  WorkflowEntrypoint,
  type WorkflowEvent,
  type WorkflowStep,
} from "cloudflare:workers";

export class MyWorkflow extends WorkflowEntrypoint {
  async run(event: WorkflowEvent, step: WorkflowStep) {
    // ...
  }
}

export class MyEntrypoint extends WorkerEntrypoint {
  greet(name: string) {
    return `Hello ${name}`;
  }
}
```

在 Wrangler 配置中通过 `workflows` 绑定或 `exports` 条目声明这些类：

```json [wrangler.json]
{
  "workflows": [{ "name": "my-workflow", "binding": "MY_WORKFLOW", "class_name": "MyWorkflow" }],
  "exports": {
    "MyEntrypoint": { "type": "worker" }
  }
}
```

### 定时任务（Cron 触发器）

当使用带有 `scheduledTasks` 的 [Nitro 任务](/docs/tasks)时，Nitro 会在构建时自动在 wrangler 配置中生成 [Cron 触发器](https://developers.cloudflare.com/workers/configuration/cron-triggers/)。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  preset: "cloudflare_module",
  experimental: {
    tasks: true,
  },
  scheduledTasks: {
    "* * * * *": ["cms:update"],
    "0 15 1 * *": ["db:cleanup"],
  }
})
```

无需手动配置 Wrangler，Nitro 会为你处理。

### 使用 Durable Objects 的 WebSocket {#websockets-with-durable-objects}

:read-more{title="Durable Objects" to="https://developers.cloudflare.com/durable-objects/"}

[WebSocket](/docs/websocket) 连接默认由 Worker 处理。每个连接彼此隔离，因此不支持[发布/订阅](/docs/websocket#pubsub)。

Worker 入口还会导出 `$DurableObject` 类。声明对应绑定后，WebSocket 升级请求会转发给该类的单个实例，因此 peer 可以共享发布/订阅主题，连接也可以[休眠](https://developers.cloudflare.com/durable-objects/best-practices/websockets/#websocket-hibernation-api)（通过 [CrossWS](https://crossws.h3.dev/adapters/cloudflare#durable-objects)）。请在 Wrangler 配置中声明绑定和导出：

```json [wrangler.json]
{
  "durable_objects": {
    "bindings": [
      {
        "name": "$DurableObject",
        "class_name": "$DurableObject"
      }
    ]
  },
  "exports": {
    "$DurableObject": { "type": "durable-object", "storage": "sqlite" }
  }
}
```

本地开发时也支持此功能，包括使用 Vite 时。添加或移除绑定后，请重启开发服务器。

你可以使用 `cloudflare:durable:init` 运行时钩子在 Durable Object 初始化时运行代码，并使用 `cloudflare:durable:alarm` 钩子处理 [alarm](https://developers.cloudflare.com/durable-objects/api/alarms/)。

::note
`cloudflare_durable` 预设已弃用，构建输出与 `cloudflare_module` 相同。
::

### 追踪 {#tracing}

**🧪 实验性功能！**

启用实验性 [`tracingChannel`](/config/advanced#tracingchannel) 选项后，Cloudflare 预设会将 Nitro 追踪通道事件（h3 路由和中间件、srvx、unstorage 操作、db0 查询等）作为[自定义 span](https://developers.cloudflare.com/workers/observability/traces/custom-spans/)报告，同时报告 Cloudflare 自动插桩事件（fetch 调用、KV 读取、D1 查询等），无需 OpenTelemetry SDK。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  preset: "cloudflare_module",
  tracingChannel: true,
});
```

必须在 Worker 上启用追踪，才能记录 span：

```jsonc [wrangler.jsonc]
{
  "observability": {
    "traces": {
      "enabled": true
    }
  }
}
```

## Cloudflare Pages

**预设：** `cloudflare_pages`

:read-more{title="Cloudflare Pages" to="https://pages.cloudflare.com/"}

::note
与该提供商的集成支持[零配置](/deploy#zero-config-providers)。
::

::warning
Cloudflare [Workers](#cloudflare-workers) 是目前推荐用于部署的新预设。如果你需要 Pages 特有的功能，请考虑使用 Cloudflare Pages。
::

以下展示了用于将 Nitro 应用部署到 Cloudflare Pages 的示例 `nitro.config.ts` 文件。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
    preset: "cloudflare_pages"
})
```

Nitro 自动生成一个 `_routes.json` 文件，用于控制哪些路由由文件提供，哪些由 Worker 脚本提供。自动生成的路由文件可以通过配置选项 `cloudflare.pages.routes` 覆盖（[了解更多](https://developers.cloudflare.com/pages/platform/functions/routing/#functions-invocation-routes)）。

路由规则中的重定向也会写入 `_redirects` 文件，Cloudflare 会将其应用到文件请求（由 Worker 处理的请求则由 Nitro 运行时重定向）。如果更具体的路由规则通过 `redirect: false` 排除某个路径，Nitro 会在重定向规则前写入一条将该路径重写到自身的规则，以便正常提供该路径下的文件。这要求规则不限定方法，且路径可用 `_redirects` 表达。限定方法（`GET /blog/feed.xml`）、含正则表达式参数或单段 `*` 的排除规则不会写入，这些路径下的文件仍会按范围更广的规则重定向。

对于已到达目标地址的请求，运行时不会再次重定向。如果重定向规则匹配自身的整个目标范围（例如从 `/docs/**` 到 `/docs/v2/**`，或从 `/**` 到 `/maintenance`），Nitro 会在重定向前写入一条将目标路径重写到自身的规则，以便正常提供文件，避免循环重定向。目标必须是同一站点上的普通路径，可以以 `/**` 结尾。如果目标包含参数、仅部分匹配重定向规则，或目标本身为 `/**`，则不会写入这条重写规则。

### 本地预览

你可以使用 [Wrangler](https://github.com/cloudflare/workers-sdk/tree/main/packages/wrangler) 在本地预览你的应用：

:pm-run{script="build"}

:pm-x{command="wrangler pages dev"}

### 手动部署

构建应用后，你可以使用 Wrangler 手动部署。

首先确保你已登录到你的 Cloudflare 账户：

:pm-x{command="wrangler login"}

然后你可以使用以下命令部署应用：

:pm-x{command="wrangler pages deploy"}


## 使用 GitHub Actions 在 CI/CD 中部署

无论你使用的是 Cloudflare Pages 还是 Cloudflare Workers，都可以使用 [Wrangler GitHub actions](https://github.com/marketplace/actions/deploy-to-cloudflare-workers-with-wrangler) 来部署应用。

::note
请记得[指示 Nitro 使用正确的预设](/deploy#changing-the-deployment-preset)。所有预设都需要这样做，包括 `cloudflare_pages`。
::

## 环境变量

Nitro 允许你通过 `process.env`、`import.meta.env` 或运行时配置，以统一的方式访问环境变量。

::note
请确保只在**事件生命周期内**访问环境变量，而不要在全局上下文中访问，因为 Cloudflare 只会在请求生命周期内提供这些变量，而不会在此之前提供。
::

**示例：**如果你已设置 `SECRET` 和 `NITRO_HELLO_THERE` 环境变量，可以通过以下方式访问它们：

```ts
import { defineHandler } from "nitro";
import { useRuntimeConfig } from "nitro/runtime-config";

console.log(process.env.SECRET) // 注意：这里位于全局作用域！因此它实际上不会生效，变量会是 undefined！

export default defineHandler((event) => {
  // 注意：下面这些方式都可以访问上面的变量
  useRuntimeConfig().helloThere
  useRuntimeConfig().secret
  process.env.NITRO_HELLO_THERE
  import.meta.env.SECRET
});
```

### 在开发模式中指定变量

对于开发，你可以使用 `.env` 或 `.env.local` 文件来指定环境变量：

```ini
NITRO_HELLO_THERE="captain"
SECRET="top-secret"
```

::note
请确保将 `.env` 和 `.env.local` 添加到 `.gitignore` 文件中，以免提交它们，因为其中可能包含敏感信息。
::

### 为本地预览指定变量

构建完成后，当你使用 `wrangler dev` 或 `wrangler pages dev` 在本地试用项目时，请在项目根目录的 `.dev.vars` 文件中指定环境变量（如 [Pages](https://developers.cloudflare.com/pages/functions/bindings/#interact-with-your-environment-variables-locally) 和 [Workers](https://developers.cloudflare.com/workers/configuration/environment-variables/#interact-with-environment-variables-locally) 文档中所述）。

如果你在开发时使用 `.env` 或 `.env.local` 文件，你的 `.dev.vars` 应该与之一致。

::note
请确保将 `.dev.vars` 添加到 `.gitignore` 文件中，以免提交它，因为其中可能包含敏感信息。
::

### 为生产环境指定变量

对于生产环境，请使用 Cloudflare 仪表板或 [`wrangler secret`](https://developers.cloudflare.com/workers/wrangler/commands/#secret) 命令来设置环境变量和密钥。

### 使用 `wrangler.toml`/`wrangler.json` 指定变量

你可以指定自定义的 `wrangler.toml`/`wrangler.json` 文件并在其中定义变量。

::warning
不建议使用此方式存储密钥等敏感数据。
::

**示例：**

::code-group

```ini [wrangler.toml]
# 共享
[vars]
NITRO_HELLO_THERE="general"
SECRET="secret"

# 为 `--env production` 用法覆盖值
[env.production.vars]
NITRO_HELLO_THERE="captain"
SECRET="top-secret"
```

```json [wrangler.json]
{
  "vars": {
    "NITRO_HELLO_THERE": "general",
    "SECRET": "secret"
  },
  "env": {
    "production": {
      "vars": {
        "NITRO_HELLO_THERE": "captain",
        "SECRET": "top-secret"
      }
    }
  }
}

```

::

## 直接访问 Cloudflare 绑定

绑定允许你与 Cloudflare 平台中的资源进行交互，例如键值数据存储（[KV](https://developers.cloudflare.com/kv/)）和无服务器 SQL 数据库（[D1](https://developers.cloudflare.com/d1/)）。

::read-more
有关绑定及其使用方式的更多详细信息，请参阅 Cloudflare 的 [Pages](https://developers.cloudflare.com/pages/functions/bindings/) 和 [Workers](https://developers.cloudflare.com/workers/configuration/bindings/#bindings) 文档。
::

::tip
Nitro 为 [KV Storage](/docs/storage) 和 [Database](/docs/database) 等基础功能提供了高级 API。为了保持使用稳定性，优先使用这些 API，而不是直接依赖底层平台 API。
::

:read-more{title="数据库层" to="/docs/database"}

:read-more{title="KV 存储" to="/docs/storage"}

你可以通过 `event.req.runtime.cloudflare.env` 从请求事件中访问绑定。例如，以下是访问 D1 绑定的方式：

```ts
import { defineHandler } from "nitro";

defineHandler(async (event) => {
  const { env } = event.req.runtime.cloudflare
  const stmt = await env.MY_D1.prepare('SELECT id FROM table')
  const { results } = await stmt.all()
})
```

### Hono 绑定（`c.env`）

Nitro 调用[服务端入口](/docs/server-entry)的 `fetch` 时只传入请求，因此直接导出的 [Hono](https://hono.dev) 应用收到的 `c.env` 为空。请封装应用以便将 Cloudflare 绑定传给 Hono。

```ts [server.ts]
import { Hono } from "hono";
import type { ServerRequest } from "nitro/types";

const app = new Hono<{ Bindings: Env }>();

app.get("/", async (c) => {
  return c.text((await c.env.MY_KV.get("key")) ?? "Not found");
});

export default {
  fetch: (req: ServerRequest) => app.fetch(req, req.runtime?.cloudflare?.env),
};
```

`Env` 是由 `wrangler types` 生成的绑定类型，详见[为绑定添加类型](#typing-bindings)。

### 绑定类型

使用 [`wrangler types`](https://developers.cloudflare.com/workers/languages/typescript/#generate-types) 根据 Wrangler 配置为绑定和 Workers 运行时生成类型。该命令会写入 `worker-configuration.d.ts` 文件，并在其中声明全局 `Env` 接口。

```json [package.json]
{
  "scripts": {
    "postinstall": "wrangler types",
    "typecheck": "wrangler types && tsc --noEmit"
  }
}
```

在 `tsconfig.json` 中包含生成的文件。该文件也提供运行时类型，因此无需安装 `@cloudflare/workers-types`。Nitro 会为你启用 [`nodejs_compat`](https://developers.cloudflare.com/workers/runtime-apis/nodejs/) 标记；如果还要使用 Node.js API，请将 `@types/node`（以及 `wrangler`）添加到开发依赖中，并在类型配置中加入 `node`：

```json [tsconfig.json]
{
  "compilerOptions": {
    "types": ["./worker-configuration.d.ts", "node"]
  }
}
```

从 `cloudflare:workers` 导入的绑定会自动获得类型：

```ts
import { defineHandler } from "nitro";
import { env } from "cloudflare:workers";

export default defineHandler(async () => {
  return env.MY_KV.get("key");
});
```

如需同时为 `event.req.runtime.cloudflare.env` 添加类型，请扩展 [srvx](https://srvx.h3.dev) 的 `CloudflareEnv` 接口：

```ts [env.d.ts]
declare module "srvx" {
  interface CloudflareEnv extends Env {}
}

export {};
```

::note
要应用此扩展，项目必须能够解析 `srvx`。使用 pnpm 时，请将它添加到开发依赖中。
::

若要使用类为自定义 [Durable Objects](#durable-objects)、[Workflows 和 `WorkerEntrypoint`](#additional-exports) 绑定添加类型，请将 Wrangler 配置中的 `main` 指向导出这些类的文件。Nitro 仍会在生成的配置中将 `main` 设置为构建后的入口。

```json [wrangler.json]
{
  "main": "./server.ts"
}
```

之后，`wrangler types` 会从该文件读取这些类：

```ts [worker-configuration.d.ts]
interface Env {
  COUNTER: DurableObjectNamespace<import("./server").Counter>;
  MY_WORKFLOW: Workflow<Parameters<import("./server").MyWorkflow["run"]>[0]["payload"]>;
  API: Service<typeof import("./server").Api>;
}
```

::tip
更改 Wrangler 配置后，请重新运行 `wrangler types`；也可以在 CI 中运行 `wrangler types --check`，以发现过期的类型。
::

### 在本地开发中访问绑定

在开发模式下，Nitro 使用 [Miniflare](https://miniflare.dev/) 模拟 Cloudflare 环境（这是 Wrangler 和生产环境中的 Cloudflare Workers 使用的相同 [`workerd`](https://github.com/cloudflare/workerd) 运行时）。这意味着绑定可以直接从请求事件中原生访问，无需单独的代理。

[`miniflare`](https://www.npmjs.com/package/miniflare) 软件包由你的项目负责管理：Nitro 会从你的 `node_modules` 中解析它，并在首次使用时提供安装选项。

要在开发模式下访问绑定，请先定义绑定。你可以在 `wrangler.jsonc`/`wrangler.json`/`wrangler.toml` 文件中完成此操作（读取 `wrangler.jsonc`、`wrangler.toml` 和 `.dev.vars` 需要安装 `wrangler` 软件包）：

::code-group

```ini [wrangler.toml]
[vars]
MY_VARIABLE="my-value"

[[kv_namespaces]]
binding = "MY_KV"
id = "xxx"
```

```json [wrangler.json]
{
  "vars": {
    "MY_VARIABLE": "my-value",
  },
  "kv_namespaces": [
    {
      "binding": "MY_KV",
      "id": "xxx"
    }
  ]
}
```

::

或者，你也可以在 `nitro.config.ts` 中使用 `cloudflare.wrangler` 选项内联定义绑定（它接受与 `wrangler.json` 相同的结构）：

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  preset: "cloudflare_module",
  cloudflare: {
    wrangler: {
      vars: {
        MY_VARIABLE: "my-value",
      },
      kv_namespaces: [{ binding: "MY_KV", id: "xxx" }],
    },
  },
})
```

从现在开始，运行

:pm-run{script="dev"}

时，你可以按照上面的示例从请求事件中访问 `MY_VARIABLE` 和 `MY_KV`。

与 `wrangler dev` 相比，有以下几点不同：

- 绑定（KV、D1、R2 等）的本地数据会持久化到 `.wrangler/state/v3`，并与 `wrangler dev` 共享。
- 无论 `compatibility_date` 如何设置，都会使用已安装的 `miniflare` 所支持的最新兼容性日期。
- 静态资源由 Nitro 提供。可以使用从 [`server.ts`](#durable-objects) 导出的本地 Durable Objects、Workflows 和 `WorkerEntrypoint`。指向其他 Worker 的绑定（`services`、`tail_consumers`、外部 Durable Objects 和 Workflows）及队列消费者默认不可用。请使用 [`cloudflare.miniflareOptions`](#miniflare-options) 配置它们。
- 设置 `cloudflare.wrangler` 后，它会与最近的 Wrangler 配置文件合并。

#### [Miniflare 选项]{#miniflare-options}

使用 `cloudflare.miniflareOptions` 选项可将 [Miniflare 选项](https://github.com/cloudflare/workers-sdk/tree/main/packages/miniflare#readme)传给开发服务器。这些选项优先于 Wrangler 配置，仅在开发环境中使用。

例如，要使用另一个通过 `wrangler dev` 运行的 Worker 中的 Durable Object，请让两个 Worker 共用一个开发注册表目录。

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  preset: "cloudflare_module",
  cloudflare: {
    miniflareOptions: {
      unsafeDevRegistryPath: ".wrangler/registry",
      durableObjects: {
        ROOM: { className: "RoomObject", scriptName: "realtime-worker" },
      },
    },
  },
})
```

然后将 `WRANGLER_REGISTRY_PATH` 环境变量设置为同一目录的绝对路径，再启动另一个 Worker。如果没有设置 `unsafeDevRegistryPath`，开发服务器就会因找不到另一个 Worker 而无法启动。

#### Wrangler environments

如果你有多个 Wrangler 环境，你可以使用 `cloudflare.wranglerEnv` 选项指定在本地开发模拟时要使用的环境：

```ts [nitro.config.ts]
import { defineConfig } from "nitro";

export default defineConfig({
  preset: 'cloudflare_module',
  cloudflare: {
    wranglerEnv: 'preview'
  }
})
```
