---
seo:
  title: 适用于各类项目的标准服务器
  description: 用同一个标准服务器构建 API、全栈应用和智能体工作流。任选框架，将同一套代码部署到 Node.js、Bun、Deno、边缘或无服务器环境。
---

::page-hero{orientation="horizontal"}

:hero-cubes

#headline
:release-link{to="/blog/v3" label="Nitro v3 正式发布"}

#title
标准[服务器]{.text-brand}

#description
从 API 到全栈应用，再到智能体工作流。

任选框架，基于 Web 标准开发，将同一套代码部署到任意平台。

#links
:app-hero-links
::

::stat-strip
---
# `animateFrom` is only where each counter starts spinning. It is a visual
# effect with no meaning, never a real measurement.
stats:
  - value: "~150 ms"
    label: 最小应用构建耗时
    animateFrom: 900
  - value: "< 50 ms"
    label: 路由重载耗时
    animateFrom: 350
  - value: "4.6 kB"
    label: Gzip 压缩后的服务器体积
    animateFrom: 100
  - value: "25+"
    label: 部署目标
    animateFrom: 0
---
::

::feature-section
---
eyebrow: 服务器入口
link: /docs/server-entry
link-label: 服务器入口文档
---
#title
使用你自己的框架

#description
任何支持 Web `fetch(request): Response` 接口的框架都可以作为你的服务器入口。只需在 `server.ts` 中导出它，它就会在匹配路由之前处理每个请求。Node 风格的 `(req, res)` 框架同样适用：将文件命名为 `server.node.ts`，Nitro 会对其进行适配。

#visual
  :::tabs
    ::::tab{label="Fetch" icon="i-lucide-globe"}
    ```ts [server.ts]
    import { defineServerEntry } from "nitro";

    export default defineServerEntry({
      fetch(req) {
        return new Response("Hello from Nitro!");
      },
    });
    ```
    ::::

    ::::tab{label="H3" icon="i-unjs-h3"}
    ```ts [server.ts]
    import { H3 } from "h3";

    const app = new H3();

    app.get("/", () => "⚡️ Hello from H3!");

    export default app;
    ```
    ::::

    ::::tab{label="Hono" icon="i-logos-hono"}
    ```ts [server.ts]
    import { Hono } from "hono";

    const app = new Hono();

    app.get("/", (c) => c.text("🔥 Hello from Hono!"));

    export default app;
    ```
    ::::

    ::::tab{label="Elysia" icon="i-skill-icons-elysia-dark"}
    ```ts [server.ts]
    import { Elysia } from "elysia";

    const app = new Elysia();

    app.get("/", () => "🦊 Hello from Elysia!");

    export default app.compile();
    ```
    ::::

    ::::tab{label="Express" icon="i-simple-icons-express"}
    ```ts [server.node.ts]
    import Express from "express";

    const app = Express();

    app.use("/", (_req, res) => {
      res.send("Hello from Express with Nitro!");
    });

    export default app;
    ```
    ::::
  :::
::

::feature-section
---
eyebrow: 全栈
reverse: true
link: /docs/vite
link-label: Vite 文档
points:
  - 在前端项目中编写 API 路由和服务端渲染逻辑
  - 共用一台开发服务器，一次构建生产版本
  - 支持 React、Vue、Solid、TanStack Start 等框架
---
#title
为你的前端添加服务器

#description
将 `nitro/vite` 插件添加到现有的 Vite 应用中。前端和服务器共用一个项目，一起部署。更喜欢 Rsbuild？它也有对应的[插件](/docs/rsbuild)。

#visual
  :::code-group
    ```ts [vite.config.ts]
    import { defineConfig } from "vite";
    import react from "@vitejs/plugin-react";
    import { nitro } from "nitro/vite";

    export default defineConfig({
      plugins: [react(), nitro({ serverDir: "./server" })],
    });
    ```

    ```ts [server/api/hello.ts]
    import { defineHandler } from "nitro";

    export default defineHandler(() => {
      return { message: "Hello from the API!" };
    });
    ```
  :::
::

::feature-section
---
eyebrow: 路由
link: /docs/routing
link-label: 路由文档
points:
  - 路由在构建时编译到服务器中
  - 动态参数、通配符和按方法区分的文件
  - 使用路由规则按模式添加缓存、重定向、代理和响应头
---
#title
文件即路由

#description
文件系统路由是可选功能。设置 `serverDir` 后，将文件放入 `routes/`，它就会成为一条路由。在文件名后追加 HTTP 方法来限定路由，嵌套文件夹来表示路径参数，用括号包裹文件夹名来对路由分组，不会影响 URL。

#visual
  :::route-map
  ---
  dir: server/routes/
  routes:
    - file: hello.get.ts
      method: GET
      route: /hello
    - file: hello.post.ts
      method: POST
      route: /hello
    - file: api/test.ts
      route: /api/test
    - file: api/[org]/[repo].ts
      route: /api/:org/:repo
    - file: (admin)/users.ts
      route: /users
  ---
  :::
::

::feature-section
---
eyebrow: 开发
reverse: true
link: /docs/cli
link-label: CLI 文档
points:
  - 路由变更后可在几毫秒内重新加载
  - 智能体无需启动服务器即可请求任意路由
  - 无需构建即可直接运行源文件（实验性功能）
---
#title
修改后立即重载

#description
开发服务器启动迅速，几乎能即时应用路由变更。使用 `nitro fetch` 直接从终端调用路由，或使用 `nitro serve` 在没有构建器的情况下运行源文件。

#visual
  ```sh [Terminal]
  # Start the dev server
  npx nitro dev

  # Request a route, with or without a running server
  npx nitro fetch /api/hello

  # Run from source, without a build step
  npx nitro serve
  ```
::

::feature-section
---
eyebrow: 部署
link: /deploy
link-label: 所有部署目标
points:
  - CI 中会自动检测提供商，无需安装适配器
  - 通过一个预设选项切换部署目标
  - 兼容性日期可让提供商行为长期保持稳定
---
#title
一个代码库，适用于所有平台

#description
同一个服务器可以构建到 Node.js、Deno、Bun、边缘 Worker 和无服务器函数。Nitro 会生成各托管平台所需的输出格式，因此你可以切换平台，无需重写服务器。

#visual
  :::deploy-grid
  ---
  more: 25+ 个目标
  moreTo: /deploy
  targets:
    - name: Node.js
      icon: i-simple-icons-nodedotjs
      to: /deploy/runtimes/node
    - name: Deno
      icon: i-simple-icons-deno
      to: /deploy/runtimes/deno
    - name: Bun
      icon: i-simple-icons-bun
      to: /deploy/runtimes/bun
    - name: Cloudflare
      icon: i-simple-icons-cloudflare
      to: /deploy/providers/cloudflare
    - name: Vercel
      icon: i-simple-icons-vercel
      to: /deploy/providers/vercel
    - name: Netlify
      icon: i-simple-icons-netlify
      to: /deploy/providers/netlify
    - name: AWS Lambda
      icon: i-simple-icons-awslambda
      to: /deploy/providers/aws
    - name: Azure
      icon: i-simple-icons-microsoftazure
      to: /deploy/providers/azure
    - name: Firebase
      icon: i-simple-icons-firebase
      to: /deploy/providers/firebase
    - name: DigitalOcean
      icon: i-simple-icons-digitalocean
      to: /deploy/providers/digitalocean
    - name: Render
      icon: i-simple-icons-render
      to: /deploy/providers/render
  ---
  :::
::

::feature-section
---
eyebrow: 输出
reverse: true
link: /docs/quick-start
link-label: 构建你的第一个服务器
---
#title
小到足以阅读

#description
一个最小 Nitro 服务器的生产构建仅包含三个文件，无需在旁边安装任何内容。依赖会被打包并进行 Tree Shaking，因此你部署的就是自己编写的代码，以及让它运行所需的少量代码。

#visual
  :::bar-chart
  ---
  title: 生产环境中的服务器代码
  unit: 0.1
  unitLabel: 每格代表 100 B
  data:
    - label: 未压缩
      value: 20.8
      display: 20.8 kB
    - label: 已压缩
      value: 11
      display: 11 kB
    - label: 已压缩 + Gzip 压缩
      value: 4.6
      display: 4.6 kB
      highlight: true
  ---
  :::
::

::feature-section
---
eyebrow: 缓存
link: /docs/cache
link-label: 缓存文档
points:
  - 默认使用 stale-while-revalidate 响应
  - 开箱即用地支持 ETag、last-modified 和 304 处理
  - 对同一键的并发请求共享单次调用
---
#title
与存储相匹配的缓存

#description
包装一个处理器或任意异步函数，Nitro 就会在应用已使用的存储层上缓存其结果。默认使用内存，也可配置为使用 Redis、Cloudflare KV、Vercel Blob 或文件系统。切换存储后端时无须改动代码。

#visual
  ```ts [server/routes/stars.ts]
  import { defineCachedHandler } from "nitro/cache";

  export default defineCachedHandler(
    async () => {
      const res = await fetch("https://api.github.com/repos/nitrojs/nitro");
      const { stargazers_count } = await res.json();
      return { stars: stargazers_count };
    },
    { maxAge: 60 * 60 }
  );
  ```
::

::feature-grid
---
eyebrow: 内置功能
title: 服务器所需的一切
description: Nitro 内置了大多数应用所需的功能，并在所有部署目标上提供统一的 API。只有实际使用的功能才会被打包。
features:
  - title: KV 存储
    description: 在文件系统、Redis、Cloudflare KV 等之上提供统一的键值 API。
    icon: key
    to: /docs/storage
  - title: 数据库
    description: 由 db0 驱动的 SQL 层，已预配置 SQLite。
    icon: db
    badge: 实验性
    to: /docs/database
  - title: 任务
    description: 一次性运行时操作，可从 CLI 运行或按 cron 计划运行。
    icon: check
    badge: 实验性
    to: /docs/tasks
  - title: WebSockets
    description: 基于 crossws 构建的跨运行时 WebSocket 支持。
    icon: ws
    to: /docs/websocket
  - title: 插件
    description: 从 plugins/ 目录接入服务器生命周期。
    icon: plug
    to: /docs/plugins
  - title: OpenAPI
    description: 根据你的处理器生成规范，并通过 Scalar 或 Swagger UI 提供服务。
    icon: file
    badge: 实验性
    to: /docs/openapi
  - title: 资源
    description: 直接提供公共文件，在运行时读取服务器资源。
    icon: image
    to: /docs/assets
  - title: 渲染器
    description: 用于处理未匹配路由的兜底处理器，支持 SSR、SPA 外壳或纯 HTML。
    icon: html
    to: /docs/renderer
  - title: 追踪
    description: 在终端中查看请求、中间件、存储和数据库调用的事件。
    icon: pulse
    badge: 实验性
    to: /config/features#tracinglogger
---
::

::call-to-action{command="nitro@latest create"}
#title
从一条命令开始

#description
创建项目脚手架，或将 Vite 插件添加到你已有的应用中。

#actions
:app-hero-links{center}
::

::sponsors
