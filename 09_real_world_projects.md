# Convex: 実務レベルの総合プロジェクト

このドキュメントでは、実務で使えるレベルの総合的なプロジェクトを構築します。

## 🎯 プロジェクト一覧

1. プロジェクト管理システム（Notion/Trello風）
2. リアルタイムドキュメントエディタ（Google Docs風）
3. ECサイトバックエンド
4. ソーシャルメディアプラットフォーム
5. リアルタイムダッシュボード

## プロジェクト1: プロジェクト管理システム

### 概要

NotionやTrelloのような、リアルタイムコラボレーション機能を持つプロジェクト管理システムを構築します。

### 機能要件

#### コア機能
- [ ] マルチテナント（組織管理）
- [ ] ワークスペース管理
- [ ] プロジェクト管理
- [ ] タスク管理（カンバンボード）
- [ ] ドキュメント管理
- [ ] リアルタイムコラボレーション
- [ ] コメント・メンション
- [ ] 通知システム
- [ ] 検索機能
- [ ] ファイル添付

#### 認証・権限
- [ ] Clerk認証
- [ ] 役割ベースアクセス制御（RBAC）
- [ ] 招待システム
- [ ] チーム管理

#### UI/UX
- [ ] ドラッグ&ドロップ
- [ ] キーボードショートカット
- [ ] モバイル対応
- [ ] ダークモード

### 技術スタック

```
フロントエンド:
- Next.js 14 (App Router)
- React
- Tailwind CSS
- shadcn/ui
- DnD Kit (ドラッグ&ドロップ)

バックエンド:
- Convex

認証:
- Clerk

決済:
- Stripe

その他:
- TypeScript
- Zod (バリデーション)
```

### プロジェクト構造

```
project-management-system/
├── app/
│   ├── (auth)/
│   │   ├── sign-in/
│   │   └── sign-up/
│   ├── (dashboard)/
│   │   ├── [orgSlug]/
│   │   │   ├── projects/
│   │   │   ├── tasks/
│   │   │   ├── documents/
│   │   │   └── settings/
│   │   └── layout.tsx
│   ├── api/
│   │   └── webhooks/
│   └── layout.tsx
├── components/
│   ├── ui/
│   ├── kanban/
│   ├── editor/
│   └── layout/
├── convex/
│   ├── schema.ts
│   ├── organizations.ts
│   ├── projects.ts
│   ├── tasks.ts
│   ├── documents.ts
│   ├── comments.ts
│   ├── notifications.ts
│   └── search.ts
└── lib/
    ├── utils.ts
    └── validations.ts
```

### データベーススキーマ

```typescript
// convex/schema.ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  // ユーザー
  users: defineTable({
    tokenIdentifier: v.string(),
    email: v.string(),
    name: v.string(),
    imageUrl: v.optional(v.string()),
    role: v.optional(v.string()),
    createdAt: v.number(),
  }).index("by_token", ["tokenIdentifier"]),

  // 組織
  organizations: defineTable({
    name: v.string(),
    slug: v.string(),
    imageUrl: v.optional(v.string()),
    plan: v.union(v.literal("free"), v.literal("pro"), v.literal("enterprise")),
    stripeCustomerId: v.optional(v.string()),
    stripeSubscriptionId: v.optional(v.string()),
    createdAt: v.number(),
  }).index("by_slug", ["slug"]),

  // 組織メンバー
  organizationMembers: defineTable({
    organizationId: v.id("organizations"),
    userId: v.id("users"),
    role: v.union(v.literal("owner"), v.literal("admin"), v.literal("member"), v.literal("guest")),
    joinedAt: v.number(),
  })
    .index("by_org", ["organizationId"])
    .index("by_user", ["userId"])
    .index("by_org_user", ["organizationId", "userId"]),

  // ワークスペース
  workspaces: defineTable({
    organizationId: v.id("organizations"),
    name: v.string(),
    description: v.optional(v.string()),
    icon: v.optional(v.string()),
    color: v.string(),
    createdBy: v.id("users"),
    createdAt: v.number(),
  }).index("by_org", ["organizationId"]),

  // プロジェクト
  projects: defineTable({
    workspaceId: v.id("workspaces"),
    name: v.string(),
    description: v.optional(v.string()),
    status: v.union(v.literal("active"), v.literal("completed"), v.literal("archived")),
    startDate: v.optional(v.number()),
    endDate: v.optional(v.number()),
    createdBy: v.id("users"),
    createdAt: v.number(),
  }).index("by_workspace", ["workspaceId", "createdAt"]),

  // カンバンボード
  boards: defineTable({
    projectId: v.id("projects"),
    name: v.string(),
    createdBy: v.id("users"),
    createdAt: v.number(),
  }).index("by_project", ["projectId"]),

  // カンバン列
  columns: defineTable({
    boardId: v.id("boards"),
    name: v.string(),
    color: v.string(),
    order: v.number(),
    createdAt: v.number(),
  }).index("by_board", ["boardId", "order"]),

  // タスク
  tasks: defineTable({
    columnId: v.id("columns"),
    projectId: v.id("projects"),
    title: v.string(),
    description: v.optional(v.string()),
    priority: v.union(v.literal("low"), v.literal("medium"), v.literal("high"), v.literal("urgent")),
    assigneeId: v.optional(v.id("users")),
    reporterId: v.id("users"),
    dueDate: v.optional(v.number()),
    estimatedHours: v.optional(v.number()),
    tags: v.array(v.string()),
    order: v.number(),
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_column", ["columnId", "order"])
    .index("by_project", ["projectId", "createdAt"])
    .index("by_assignee", ["assigneeId", "dueDate"]),

  // ドキュメント
  documents: defineTable({
    projectId: v.optional(v.id("projects")),
    workspaceId: v.id("workspaces"),
    title: v.string(),
    content: v.string(), // JSON (Tiptap/Slate)
    icon: v.optional(v.string()),
    coverImage: v.optional(v.string()),
    isPublished: v.boolean(),
    parentId: v.optional(v.id("documents")),
    createdBy: v.id("users"),
    createdAt: v.number(),
    updatedAt: v.number(),
  })
    .index("by_workspace", ["workspaceId", "createdAt"])
    .index("by_project", ["projectId", "createdAt"])
    .index("by_parent", ["parentId"]),

  // コメント
  comments: defineTable({
    entityType: v.union(v.literal("task"), v.literal("document")),
    entityId: v.string(), // タスクIDまたはドキュメントID
    content: v.string(),
    mentions: v.array(v.id("users")),
    authorId: v.id("users"),
    createdAt: v.number(),
    updatedAt: v.optional(v.number()),
  }).index("by_entity", ["entityType", "entityId", "createdAt"]),

  // 添付ファイル
  attachments: defineTable({
    entityType: v.union(v.literal("task"), v.literal("document"), v.literal("comment")),
    entityId: v.string(),
    storageId: v.string(),
    name: v.string(),
    type: v.string(),
    size: v.number(),
    uploadedBy: v.id("users"),
    uploadedAt: v.number(),
  }).index("by_entity", ["entityType", "entityId"]),

  // アクティビティログ
  activities: defineTable({
    organizationId: v.id("organizations"),
    entityType: v.string(),
    entityId: v.string(),
    action: v.string(),
    userId: v.id("users"),
    metadata: v.optional(v.any()),
    timestamp: v.number(),
  }).index("by_org", ["organizationId", "timestamp"]),

  // 通知
  notifications: defineTable({
    userId: v.id("users"),
    type: v.string(),
    title: v.string(),
    content: v.string(),
    entityType: v.optional(v.string()),
    entityId: v.optional(v.string()),
    isRead: v.boolean(),
    createdAt: v.number(),
  }).index("by_user", ["userId", "createdAt"]),

  // 検索インデックス
  searchIndex: defineTable({
    entityType: v.string(),
    entityId: v.string(),
    title: v.string(),
    content: v.string(),
    organizationId: v.id("organizations"),
    updatedAt: v.number(),
  })
    .index("by_org", ["organizationId"])
    .searchIndex("search_content", {
      searchField: "content",
      filterFields: ["organizationId", "entityType"],
    }),
});
```

### 主要機能の実装例

#### タスクのドラッグ&ドロップ

```typescript
// convex/tasks.ts
export const moveTask = mutation({
  args: {
    taskId: v.id("tasks"),
    newColumnId: v.id("columns"),
    newOrder: v.number(),
  },
  handler: async (ctx, args) => {
    const task = await ctx.db.get(args.taskId);
    if (!task) {
      throw new Error("Task not found");
    }

    const oldColumnId = task.columnId;

    // 同じ列内での移動
    if (oldColumnId === args.newColumnId) {
      const tasks = await ctx.db
        .query("tasks")
        .withIndex("by_column", (q) => q.eq("columnId", args.newColumnId))
        .collect();

      // order の再計算
      const sortedTasks = tasks
        .filter((t) => t._id !== args.taskId)
        .sort((a, b) => a.order - b.order);

      sortedTasks.splice(args.newOrder, 0, task);

      await Promise.all(
        sortedTasks.map((t, index) =>
          ctx.db.patch(t._id, { order: index })
        )
      );
    } else {
      // 異なる列への移動
      await ctx.db.patch(args.taskId, {
        columnId: args.newColumnId,
        order: args.newOrder,
        updatedAt: Date.now(),
      });

      // 古い列のタスクの order を再計算
      const oldTasks = await ctx.db
        .query("tasks")
        .withIndex("by_column", (q) => q.eq("columnId", oldColumnId))
        .collect();

      await Promise.all(
        oldTasks
          .sort((a, b) => a.order - b.order)
          .map((t, index) => ctx.db.patch(t._id, { order: index }))
      );

      // 新しい列のタスクの order を再計算
      const newTasks = await ctx.db
        .query("tasks")
        .withIndex("by_column", (q) => q.eq("columnId", args.newColumnId))
        .collect();

      const sortedNewTasks = newTasks
        .filter((t) => t._id !== args.taskId)
        .sort((a, b) => a.order - b.order);

      sortedNewTasks.splice(args.newOrder, 0, task);

      await Promise.all(
        sortedNewTasks.map((t, index) =>
          ctx.db.patch(t._id, { order: index })
        )
      );
    }

    // アクティビティログ
    await ctx.db.insert("activities", {
      organizationId: task.organizationId,
      entityType: "task",
      entityId: args.taskId,
      action: "moved",
      userId: (await getUserByIdentity(ctx))._id,
      metadata: { from: oldColumnId, to: args.newColumnId },
      timestamp: Date.now(),
    });
  },
});
```

#### リアルタイム検索

```typescript
// convex/search.ts
export const search = query({
  args: {
    organizationId: v.id("organizations"),
    query: v.string(),
    entityTypes: v.optional(v.array(v.string())),
  },
  handler: async (ctx, args) => {
    await requireRole(ctx, args.organizationId, "member");

    let searchQuery = ctx.db
      .query("searchIndex")
      .withSearchIndex("search_content", (q) =>
        q.search("content", args.query).eq("organizationId", args.organizationId)
      );

    if (args.entityTypes && args.entityTypes.length > 0) {
      searchQuery = searchQuery.filter((q) =>
        q.or(
          ...args.entityTypes!.map((type) =>
            q.eq(q.field("entityType"), type)
          )
        )
      );
    }

    const results = await searchQuery.take(20);

    // 実際のエンティティを取得
    const entities = await Promise.all(
      results.map(async (result) => {
        let entity;
        switch (result.entityType) {
          case "task":
            entity = await ctx.db.get(result.entityId as Id<"tasks">);
            break;
          case "document":
            entity = await ctx.db.get(result.entityId as Id<"documents">);
            break;
          case "project":
            entity = await ctx.db.get(result.entityId as Id<"projects">);
            break;
        }

        return {
          type: result.entityType,
          entity,
        };
      })
    );

    return entities.filter((e) => e.entity !== null);
  },
});

// 検索インデックスの更新（タスク作成・更新時に呼ぶ）
export const updateSearchIndex = internalMutation({
  args: {
    entityType: v.string(),
    entityId: v.string(),
    title: v.string(),
    content: v.string(),
    organizationId: v.id("organizations"),
  },
  handler: async (ctx, args) => {
    const existing = await ctx.db
      .query("searchIndex")
      .filter((q) =>
        q.and(
          q.eq(q.field("entityType"), args.entityType),
          q.eq(q.field("entityId"), args.entityId)
        )
      )
      .unique();

    if (existing) {
      await ctx.db.patch(existing._id, {
        title: args.title,
        content: args.content,
        updatedAt: Date.now(),
      });
    } else {
      await ctx.db.insert("searchIndex", {
        ...args,
        updatedAt: Date.now(),
      });
    }
  },
});
```

#### 通知システム

```typescript
// convex/notifications.ts
export const create = internalMutation({
  args: {
    userId: v.id("users"),
    type: v.string(),
    title: v.string(),
    content: v.string(),
    entityType: v.optional(v.string()),
    entityId: v.optional(v.string()),
  },
  handler: async (ctx, args) => {
    await ctx.db.insert("notifications", {
      ...args,
      isRead: false,
      createdAt: Date.now(),
    });
  },
});

export const list = query({
  args: { limit: v.optional(v.number()) },
  handler: async (ctx, args) => {
    const user = await getUserByIdentity(ctx);

    return await ctx.db
      .query("notifications")
      .withIndex("by_user", (q) => q.eq("userId", user._id))
      .order("desc")
      .take(args.limit || 20);
  },
});

export const markAsRead = mutation({
  args: { notificationId: v.id("notifications") },
  handler: async (ctx, args) => {
    const user = await getUserByIdentity(ctx);
    const notification = await ctx.db.get(args.notificationId);

    if (!notification || notification.userId !== user._id) {
      throw new Error("Unauthorized");
    }

    await ctx.db.patch(args.notificationId, { isRead: true });
  },
});

export const unreadCount = query({
  handler: async (ctx) => {
    const user = await getUserByIdentity(ctx);

    const notifications = await ctx.db
      .query("notifications")
      .withIndex("by_user", (q) => q.eq("userId", user._id))
      .filter((q) => q.eq(q.field("isRead"), false))
      .collect();

    return notifications.length;
  },
});

// メンション時に通知を作成
export const notifyMentions = internalMutation({
  args: {
    mentionedUserIds: v.array(v.id("users")),
    type: v.string(),
    title: v.string(),
    content: v.string(),
    entityType: v.string(),
    entityId: v.string(),
  },
  handler: async (ctx, args) => {
    await Promise.all(
      args.mentionedUserIds.map((userId) =>
        ctx.db.insert("notifications", {
          userId,
          type: args.type,
          title: args.title,
          content: args.content,
          entityType: args.entityType,
          entityId: args.entityId,
          isRead: false,
          createdAt: Date.now(),
        })
      )
    );
  },
});
```

### フロントエンド実装のポイント

#### Kanbanボード

```typescript
// components/kanban/Board.tsx
"use client";

import { useQuery, useMutation } from "convex/react";
import { api } from "@/convex/_generated/api";
import {
  DndContext,
  DragEndEvent,
  DragOverlay,
  DragStartEvent,
} from "@dnd-kit/core";
import { useState } from "react";

export function KanbanBoard({ boardId }: { boardId: Id<"boards"> }) {
  const columns = useQuery(api.boards.getColumns, { boardId });
  const moveTask = useMutation(api.tasks.moveTask);
  const [activeTask, setActiveTask] = useState<any>(null);

  const handleDragStart = (event: DragStartEvent) => {
    setActiveTask(event.active.data.current?.task);
  };

  const handleDragEnd = (event: DragEndEvent) => {
    const { active, over } = event;

    if (!over) return;

    const taskId = active.id as Id<"tasks">;
    const newColumnId = over.id as Id<"columns">;
    const newOrder = over.data.current?.order || 0;

    moveTask({ taskId, newColumnId, newOrder });
    setActiveTask(null);
  };

  return (
    <DndContext onDragStart={handleDragStart} onDragEnd={handleDragEnd}>
      <div className="flex gap-4 overflow-x-auto p-4">
        {columns?.map((column) => (
          <Column key={column._id} column={column} />
        ))}
      </div>

      <DragOverlay>
        {activeTask && <TaskCard task={activeTask} />}
      </DragOverlay>
    </DndContext>
  );
}
```

## プロジェクト2-5の概要

### プロジェクト2: リアルタイムドキュメントエディタ

**主要機能**:
- Tiptap/Slateによるリッチテキストエディタ
- Operational Transformationによる同時編集
- コメント・提案機能
- バージョン履歴
- エクスポート（PDF、Markdown）

**技術的チャレンジ**:
- OTアルゴリズムの実装
- コンフリクト解決
- 大規模ドキュメントのパフォーマンス

### プロジェクト3: ECサイトバックエンド

**主要機能**:
- 商品カタログ
- 在庫管理
- ショッピングカート
- 注文処理
- Stripe決済統合
- 注文履歴
- レビュー・評価

**技術的チャレンジ**:
- トランザクション処理
- 在庫の同期
- 決済フロー
- レコメンデーション

### プロジェクト4: ソーシャルメディアプラットフォーム

**主要機能**:
- 投稿・フィード
- フォロー・フォロワー
- いいね・コメント
- リアルタイム通知
- メッセージング
- 画像・動画アップロード

**技術的チャレンジ**:
- フィードアルゴリズム
- スケーラビリティ
- リアルタイム更新
- メディア最適化

### プロジェクト5: リアルタイムダッシュボード

**主要機能**:
- メトリクス可視化
- リアルタイムグラフ
- アラート・通知
- データエクスポート
- カスタムウィジェット

**技術的チャレンジ**:
- 大量データの集計
- リアルタイム更新
- グラフのパフォーマンス

## 🎓 実装のベストプラクティス

### 1. コード構成

```
convex/
├── _generated/
├── lib/
│   ├── auth.ts          # 認証ヘルパー
│   ├── permissions.ts   # 権限チェック
│   └── validators.ts    # バリデーション
├── internal/            # 内部関数
├── http.ts              # HTTPエンドポイント
├── crons.ts             # Cronジョブ
└── schema.ts
```

### 2. エラーハンドリング

```typescript
// エラークラスの定義
export class AppError extends Error {
  constructor(
    message: string,
    public code: string,
    public status: number = 400
  ) {
    super(message);
  }
}

// 使用例
if (!user) {
  throw new AppError("User not found", "USER_NOT_FOUND", 404);
}
```

### 3. テスト

```typescript
// convex/tasks.test.ts
import { test, expect } from "vitest";
import { convexTest } from "convex-test";
import schema from "./schema";
import { api } from "./_generated/api";

test("create and move task", async () => {
  const t = convexTest(schema);

  const columnId = await t.mutation(api.columns.create, {
    boardId,
    name: "To Do",
  });

  const taskId = await t.mutation(api.tasks.create, {
    columnId,
    title: "Test task",
  });

  const newColumnId = await t.mutation(api.columns.create, {
    boardId,
    name: "In Progress",
  });

  await t.mutation(api.tasks.moveTask, {
    taskId,
    newColumnId,
    newOrder: 0,
  });

  const task = await t.query(api.tasks.get, { taskId });
  expect(task.columnId).toBe(newColumnId);
});
```

### 4. パフォーマンス監視

```typescript
// convex/lib/metrics.ts
export const trackPerformance = internalMutation({
  args: {
    operation: v.string(),
    duration: v.number(),
    metadata: v.optional(v.any()),
  },
  handler: async (ctx, args) => {
    await ctx.db.insert("metrics", {
      ...args,
      timestamp: Date.now(),
    });

    // 閾値を超えたらアラート
    if (args.duration > 1000) {
      await ctx.db.insert("alerts", {
        type: "slow_operation",
        message: `${args.operation} took ${args.duration}ms`,
        severity: "warning",
        timestamp: Date.now(),
      });
    }
  },
});
```

## 🚀 デプロイメント

### 本番環境チェックリスト

- [ ] 環境変数の設定
- [ ] Stripeのプロダクションキー
- [ ] Clerkのプロダクション環境
- [ ] エラートラッキング（Sentry）
- [ ] モニタリング（Axiom）
- [ ] バックアップ設定
- [ ] レート制限
- [ ] セキュリティヘッダー
- [ ] CORS設定

### デプロイコマンド

```bash
# Convexデプロイ
npx convex deploy --prod

# Vercelデプロイ
vercel --prod
```

## 📚 まとめ

おめでとうございます！このカリキュラムを完了すれば、Convexを使って実務レベルのアプリケーションを構築できるようになっているはずです。

### 次のステップ

1. **独自プロジェクトの構築**: 学んだことを活かして、自分のアイデアを実装
2. **コミュニティへの貢献**: Convexエコシステムへの貢献
3. **継続的な学習**: 新機能のキャッチアップ

### 参考リソース

- **Convex公式ドキュメント**: https://docs.convex.dev
- **Convex Discord**: コミュニティサポート
- **GitHub Examples**: https://github.com/get-convex
- **Stack Blog**: https://stack.convex.dev

Happy coding with Convex! 🎉
