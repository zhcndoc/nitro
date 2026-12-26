使用 Pothos 定义模式，使用 GraphQL Yoga 处理请求，构建 GraphQL API。本例展示了如何通过 Pothos 对象引用和字段解析器构建类型安全的模式，并通过 Nitro 的文件系统路由提供服务。

## GraphQL 路由

```ts [server/routes/graphql.ts]
import { createYoga } from "graphql-yoga";
import { defineHandler, type H3Event } from "nitro";
import { schema } from "../graphql/schema.ts";

const yoga = createYoga<{ event: H3Event }>({
  schema,
  fetchAPI: { Response },
});

export default defineHandler((event) => yoga.handleRequest(event.req as Request, { event }));
```

Yoga 实例只创建一次，可在多个请求间复用。GraphQL 端点位于 `/graphql`，在浏览器中打开即可看到 GraphiQL 交互界面。

## 模式构建器

```ts [server/graphql/builder.ts]
import SchemaBuilder from "@pothos/core";
import type { H3Event } from "nitro";

export const builder = new SchemaBuilder<{
  Context: { event: H3Event };
}>({});

builder.queryType({});

// Make the builder depend on the schema in development, so that editing a schema file
// also reloads the builder (otherwise types are registered twice)
// https://github.com/hayes/pothos/issues/49#issuecomment-836056530
if (import.meta.dev) {
  import("./schema.ts");
}
```

创建带类型信息的模式构建器，将 H3 事件放入上下文，以便解析器访问当前请求。模式文件通过 `import.meta.glob` 自动加载。

```ts [server/graphql/schema.ts]
import { builder } from "./builder.ts";

// Run all side effects to add the fields
import.meta.glob("./schema/**/*.ts", { eager: true });

export const schema = builder.toSchema();
```

## 定义类型

每个类型都使用 Pothos 对象引用在独立的文件中定义。

```ts [server/graphql/schema/post.ts]
import { Comments, type IPost, Posts, Users } from "../../utils/data.ts";
import { builder } from "../builder.ts";
import { Comment } from "./comment.ts";
import { User } from "./user.ts";

export const Post = builder.objectRef<IPost>("Post");

Post.implement({
  fields: (t) => ({
    id: t.exposeID("id"),
    title: t.exposeString("title"),
    content: t.exposeString("content"),
    author: t.field({
      type: User,
      nullable: true,
      resolve: (post) => Users.get(post.authorId),
    }),
    comments: t.field({
      type: [Comment],
      resolve: (post) => [...Comments.values()].filter((comment) => comment.postId === post.id),
    }),
  }),
});

builder.queryFields((t) => ({
  post: t.field({
    type: Post,
    nullable: true,
    args: {
      id: t.arg.id({ required: true }),
    },
    resolve: (_root, args) => Posts.get(String(args.id)),
  }),
}));
```

使用 `builder.objectRef` 将 TypeScript 类型绑定到 GraphQL 类型，然后使用解析器实现字段。通过 `builder.queryFields` 定义获取数据的入口。
