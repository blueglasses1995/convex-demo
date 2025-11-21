# Convex: 上級ハンズオン

上級ハンズオンでは、エンタープライズレベルの機能を実装します。

## 🎯 学習目標

- マルチテナントSaaSアーキテクチャ
- リアルタイムコラボレーション
- 高度なクエリ最適化
- カスタム認証システム
- 決済統合

## プロジェクト1: マルチテナントSaaS

### 所要時間: 8-10時間

### アーキテクチャ設計

```
組織（Organization）
  ├─ メンバー（Members）
  ├─ プロジェクト（Projects）
  │   ├─ タスク（Tasks）
  │   └─ コメント（Comments）
  └─ 招待（Invitations）
```

### 完全なスキーマ

```typescript
// convex/schema.ts
export default defineSchema({
  organizations: defineTable({
    name: v.string(),
    slug: v.string(),
    plan: v.union(v.literal("free"), v.literal("pro"), v.literal("enterprise")),
    stripeCustomerId: v.optional(v.string()),
    createdAt: v.number(),
  }).index("by_slug", ["slug"]),

  organizationMembers: defineTable({
    organizationId: v.id("organizations"),
    userId: v.id("users"),
    role: v.union(v.literal("owner"), v.literal("admin"), v.literal("member")),
    joinedAt: v.number(),
  })
    .index("by_org", ["organizationId"])
    .index("by_user", ["userId"])
    .index("by_org_user", ["organizationId", "userId"]),

  projects: defineTable({
    organizationId: v.id("organizations"),
    name: v.string(),
    description: v.optional(v.string()),
    status: v.union(v.literal("active"), v.literal("archived")),
    createdBy: v.id("users"),
    createdAt: v.number(),
  }).index("by_org", ["organizationId", "createdAt"]),

  tasks: defineTable({
    projectId: v.id("projects"),
    title: v.string(),
    description: v.optional(v.string()),
    status: v.union(
      v.literal("todo"),
      v.literal("in_progress"),
      v.literal("done")
    ),
    priority: v.union(v.literal("low"), v.literal("medium"), v.literal("high")),
    assigneeId: v.optional(v.id("users")),
    dueDate: v.optional(v.number()),
    createdBy: v.id("users"),
    createdAt: v.number(),
  })
    .index("by_project", ["projectId", "createdAt"])
    .index("by_assignee", ["assigneeId", "status"]),
});
```

### 組織管理機能

```typescript
// convex/organizations.ts
export const create = mutation({
  args: {
    name: v.string(),
    slug: v.string(),
  },
  handler: async (ctx, args) => {
    const user = await getUserByIdentity(ctx);

    // Slug重複チェック
    const existing = await ctx.db
      .query("organizations")
      .withIndex("by_slug", (q) => q.eq("slug", args.slug))
      .unique();

    if (existing) {
      throw new Error("Organization slug already exists");
    }

    // 組織作成
    const orgId = await ctx.db.insert("organizations", {
      name: args.name,
      slug: args.slug,
      plan: "free",
      createdAt: Date.now(),
    });

    // 作成者をオーナーとして追加
    await ctx.db.insert("organizationMembers", {
      organizationId: orgId,
      userId: user._id,
      role: "owner",
      joinedAt: Date.now(),
    });

    return orgId;
  },
});

export const get = query({
  args: { slug: v.string() },
  handler: async (ctx, args) => {
    const org = await ctx.db
      .query("organizations")
      .withIndex("by_slug", (q) => q.eq("slug", args.slug))
      .unique();

    if (!org) {
      throw new Error("Organization not found");
    }

    // 現在のユーザーのメンバーシップを確認
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      return null;
    }

    const user = await getUserByIdentity(ctx);
    const membership = await ctx.db
      .query("organizationMembers")
      .withIndex("by_org_user", (q) =>
        q.eq("organizationId", org._id).eq("userId", user._id)
      )
      .unique();

    if (!membership) {
      throw new Error("Not a member of this organization");
    }

    return {
      ...org,
      role: membership.role,
    };
  },
});

// 権限チェックヘルパー
export const requireRole = async (
  ctx: MutationCtx | QueryCtx,
  orgId: Id<"organizations">,
  minRole: "owner" | "admin" | "member"
) => {
  const user = await getUserByIdentity(ctx);

  const membership = await ctx.db
    .query("organizationMembers")
    .withIndex("by_org_user", (q) =>
      q.eq("organizationId", orgId).eq("userId", user._id)
    )
    .unique();

  if (!membership) {
    throw new Error("Not a member of this organization");
  }

  const roleHierarchy = { owner: 3, admin: 2, member: 1 };
  if (roleHierarchy[membership.role] < roleHierarchy[minRole]) {
    throw new Error("Insufficient permissions");
  }

  return membership;
};
```

### プロジェクト管理

```typescript
// convex/projects.ts
export const create = mutation({
  args: {
    organizationId: v.id("organizations"),
    name: v.string(),
    description: v.optional(v.string()),
  },
  handler: async (ctx, args) => {
    const user = await getUserByIdentity(ctx);

    // 権限チェック（Admin以上）
    await requireRole(ctx, args.organizationId, "admin");

    const projectId = await ctx.db.insert("projects", {
      organizationId: args.organizationId,
      name: args.name,
      description: args.description,
      status: "active",
      createdBy: user._id,
      createdAt: Date.now(),
    });

    return projectId;
  },
});

export const list = query({
  args: { organizationId: v.id("organizations") },
  handler: async (ctx, args) => {
    // メンバーシップ確認
    await requireRole(ctx, args.organizationId, "member");

    const projects = await ctx.db
      .query("projects")
      .withIndex("by_org", (q) => q.eq("organizationId", args.organizationId))
      .filter((q) => q.eq(q.field("status"), "active"))
      .collect();

    return projects;
  },
});

export const getWithStats = query({
  args: { projectId: v.id("projects") },
  handler: async (ctx, args) => {
    const project = await ctx.db.get(args.projectId);
    if (!project) {
      throw new Error("Project not found");
    }

    // メンバーシップ確認
    await requireRole(ctx, project.organizationId, "member");

    // タスク統計
    const tasks = await ctx.db
      .query("tasks")
      .withIndex("by_project", (q) => q.eq("projectId", args.projectId))
      .collect();

    const stats = {
      total: tasks.length,
      todo: tasks.filter((t) => t.status === "todo").length,
      inProgress: tasks.filter((t) => t.status === "in_progress").length,
      done: tasks.filter((t) => t.status === "done").length,
    };

    return {
      ...project,
      stats,
    };
  },
});
```

## プロジェクト2: リアルタイムコラボレーション

### 所要時間: 6-8時間

### OT（Operational Transformation）によるコラボレーション編集

```typescript
// convex/schema.ts（追加）
documents: defineTable({
  organizationId: v.id("organizations"),
  title: v.string(),
  content: v.string(), // JSON形式のドキュメント
  version: v.number(),
  createdBy: v.id("users"),
  createdAt: v.number(),
  updatedAt: v.number(),
}).index("by_org", ["organizationId"]),

documentOperations: defineTable({
  documentId: v.id("documents"),
  version: v.number(),
  userId: v.id("users"),
  operations: v.array(v.any()), // OT operations
  timestamp: v.number(),
}).index("by_document", ["documentId", "version"]),

documentCursors: defineTable({
  documentId: v.id("documents"),
  userId: v.id("users"),
  position: v.object({
    line: v.number(),
    column: v.number(),
  }),
  color: v.string(),
  lastUpdate: v.number(),
}).index("by_document", ["documentId", "lastUpdate"]),
```

### ドキュメント操作

```typescript
// convex/documents.ts
export const create = mutation({
  args: {
    organizationId: v.id("organizations"),
    title: v.string(),
  },
  handler: async (ctx, args) => {
    const user = await getUserByIdentity(ctx);
    await requireRole(ctx, args.organizationId, "member");

    const docId = await ctx.db.insert("documents", {
      organizationId: args.organizationId,
      title: args.title,
      content: JSON.stringify({ blocks: [] }), // Slate.js形式
      version: 0,
      createdBy: user._id,
      createdAt: Date.now(),
      updatedAt: Date.now(),
    });

    return docId;
  },
});

export const applyOperations = mutation({
  args: {
    documentId: v.id("documents"),
    baseVersion: v.number(),
    operations: v.array(v.any()),
  },
  handler: async (ctx, args) => {
    const user = await getUserByIdentity(ctx);
    const doc = await ctx.db.get(args.documentId);

    if (!doc) {
      throw new Error("Document not found");
    }

    await requireRole(ctx, doc.organizationId, "member");

    // バージョンチェック
    if (args.baseVersion !== doc.version) {
      // コンフリクト検出 - クライアントに再同期を要求
      throw new Error("Version conflict");
    }

    // 操作を適用
    const content = JSON.parse(doc.content);
    const newContent = applyOps(content, args.operations);

    const newVersion = doc.version + 1;

    // ドキュメント更新
    await ctx.db.patch(args.documentId, {
      content: JSON.stringify(newContent),
      version: newVersion,
      updatedAt: Date.now(),
    });

    // 操作履歴を保存
    await ctx.db.insert("documentOperations", {
      documentId: args.documentId,
      version: newVersion,
      userId: user._id,
      operations: args.operations,
      timestamp: Date.now(),
    });

    return { version: newVersion };
  },
});

// カーソル位置の更新
export const updateCursor = mutation({
  args: {
    documentId: v.id("documents"),
    line: v.number(),
    column: v.number(),
  },
  handler: async (ctx, args) => {
    const user = await getUserByIdentity(ctx);

    const existing = await ctx.db
      .query("documentCursors")
      .withIndex("by_document", (q) => q.eq("documentId", args.documentId))
      .filter((q) => q.eq(q.field("userId"), user._id))
      .unique();

    const cursorData = {
      documentId: args.documentId,
      userId: user._id,
      position: { line: args.line, column: args.column },
      color: user.color || "#000000",
      lastUpdate: Date.now(),
    };

    if (existing) {
      await ctx.db.patch(existing._id, cursorData);
    } else {
      await ctx.db.insert("documentCursors", cursorData);
    }
  },
});

// アクティブなカーソルを取得
export const getCursors = query({
  args: { documentId: v.id("documents") },
  handler: async (ctx, args) => {
    const threshold = Date.now() - 30000; // 30秒以内

    const cursors = await ctx.db
      .query("documentCursors")
      .withIndex("by_document", (q) => q.eq("documentId", args.documentId))
      .filter((q) => q.gt(q.field("lastUpdate"), threshold))
      .collect();

    // ユーザー情報を取得
    const cursorsWithUsers = await Promise.all(
      cursors.map(async (cursor) => ({
        ...cursor,
        user: await ctx.db.get(cursor.userId),
      }))
    );

    return cursorsWithUsers;
  },
});
```

## プロジェクト3: 高度なクエリ最適化

### N+1問題の解決

```typescript
// 悪い例
export const getBadProjects = query({
  handler: async (ctx) => {
    const projects = await ctx.db.query("projects").collect();

    // N+1問題！
    const projectsWithTasks = await Promise.all(
      projects.map(async (project) => ({
        ...project,
        tasks: await ctx.db
          .query("tasks")
          .withIndex("by_project", (q) => q.eq("projectId", project._id))
          .collect(),
      }))
    );

    return projectsWithTasks;
  },
});

// 良い例
export const getOptimizedProjects = query({
  handler: async (ctx) => {
    const projects = await ctx.db.query("projects").collect();

    // 一括でタスクを取得
    const allTasks = await ctx.db.query("tasks").collect();

    // メモリ内でグループ化
    const tasksByProject = allTasks.reduce((acc, task) => {
      if (!acc[task.projectId]) {
        acc[task.projectId] = [];
      }
      acc[task.projectId].push(task);
      return acc;
    }, {} as Record<Id<"projects">, typeof allTasks>);

    return projects.map((project) => ({
      ...project,
      tasks: tasksByProject[project._id] || [],
    }));
  },
});
```

### キャッシング戦略

```typescript
// convex/cache.ts
export const getCachedStats = query({
  args: { organizationId: v.id("organizations") },
  handler: async (ctx, args) => {
    // キャッシュを確認
    const cache = await ctx.db
      .query("stats_cache")
      .withIndex("by_org", (q) => q.eq("organizationId", args.organizationId))
      .unique();

    const cacheAge = cache ? Date.now() - cache.updatedAt : Infinity;
    const maxAge = 5 * 60 * 1000; // 5分

    if (cache && cacheAge < maxAge) {
      return cache.stats;
    }

    // キャッシュミス：再計算
    const stats = await calculateStats(ctx, args.organizationId);

    if (cache) {
      await ctx.db.patch(cache._id, {
        stats,
        updatedAt: Date.now(),
      });
    } else {
      await ctx.db.insert("stats_cache", {
        organizationId: args.organizationId,
        stats,
        updatedAt: Date.now(),
      });
    }

    return stats;
  },
});

// キャッシュ無効化
export const invalidateCache = internalMutation({
  args: { organizationId: v.id("organizations") },
  handler: async (ctx, args) => {
    const cache = await ctx.db
      .query("stats_cache")
      .withIndex("by_org", (q) => q.eq("organizationId", args.organizationId))
      .unique();

    if (cache) {
      await ctx.db.delete(cache._id);
    }
  },
});
```

## プロジェクト4: Stripe決済統合

### 所要時間: 4-6時間

```typescript
// convex/stripe.ts
import { action } from "./_generated/server";
import { v } from "convex/values";
import Stripe from "stripe";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: "2023-10-16",
});

export const createCheckoutSession = action({
  args: {
    organizationId: v.id("organizations"),
    priceId: v.string(),
  },
  handler: async (ctx, args) => {
    const org = await ctx.runQuery(api.organizations.get, {
      organizationId: args.organizationId,
    });

    const session = await stripe.checkout.sessions.create({
      mode: "subscription",
      payment_method_types: ["card"],
      line_items: [
        {
          price: args.priceId,
          quantity: 1,
        },
      ],
      success_url: `${process.env.NEXT_PUBLIC_URL}/org/${org.slug}/billing?success=true`,
      cancel_url: `${process.env.NEXT_PUBLIC_URL}/org/${org.slug}/billing?canceled=true`,
      metadata: {
        organizationId: args.organizationId,
      },
    });

    return { url: session.url };
  },
});

// Webhook処理
export const handleWebhook = httpAction(async (ctx, request) => {
  const signature = request.headers.get("stripe-signature");
  if (!signature) {
    return new Response("No signature", { status: 400 });
  }

  const body = await request.text();

  try {
    const event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    );

    switch (event.type) {
      case "checkout.session.completed": {
        const session = event.data.object;
        await ctx.runMutation(internal.stripe.onCheckoutCompleted, {
          organizationId: session.metadata!.organizationId,
          customerId: session.customer as string,
        });
        break;
      }

      case "customer.subscription.updated": {
        const subscription = event.data.object;
        await ctx.runMutation(internal.stripe.onSubscriptionUpdated, {
          customerId: subscription.customer as string,
          status: subscription.status,
        });
        break;
      }
    }

    return new Response(null, { status: 200 });
  } catch (error) {
    return new Response("Webhook error", { status: 400 });
  }
});
```

## 💭 学習のポイント

### マルチテナント設計
- 組織単位でのデータ分離
- 役割ベースアクセス制御
- スケーラブルなアーキテクチャ

### リアルタイムコラボレーション
- Operational Transformation
- カーソル位置の共有
- コンフリクト解決

### パフォーマンス最適化
- N+1問題の回避
- キャッシング戦略
- バッチ処理

### 外部サービス統合
- Stripe決済
- Webhook処理
- セキュアなAPI連携

## 🚀 次のステップ

上級をマスターしたら、実務プロジェクトに挑戦しましょう：

→ **次のドキュメント**: `09_real_world_projects.md`
