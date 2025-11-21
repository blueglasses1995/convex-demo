# Convex: 各機能詳細ガイド

このドキュメントでは、Convexの各機能について実践的な詳細を解説します。

## 📚 目次

1. [高度なクエリパターン](#1-高度なクエリパターン)
2. [トランザクションと並行制御](#2-トランザクションと並行制御)
3. [リアルタイム機能の最適化](#3-リアルタイム機能の最適化)
4. [ファイルストレージの実践](#4-ファイルストレージの実践)
5. [認証の高度な実装](#5-認証の高度な実装)
6. [パフォーマンスチューニング](#6-パフォーマンスチューニング)
7. [エラーハンドリング](#7-エラーハンドリング)
8. [テスト戦略](#8-テスト戦略)
9. [本番環境のベストプラクティス](#9-本番環境のベストプラクティス)

## 1. 高度なクエリパターン

### 1.1 ページネーション

```typescript
// convex/messages.ts
import { query } from "./_generated/server";
import { v } from "convex/values";

export const listWithPagination = query({
  args: {
    channelId: v.id("channels"),
    paginationOpts: v.object({
      numItems: v.number(),
      cursor: v.union(v.string(), v.null()),
    }),
  },
  handler: async (ctx, args) => {
    const results = await ctx.db
      .query("messages")
      .withIndex("by_channel_time", (q) =>
        q.eq("channelId", args.channelId)
      )
      .order("desc")
      .paginate(args.paginationOpts);

    return results;
  },
});
```

```typescript
// クライアント側
import { usePaginatedQuery } from "convex/react";

function MessageList({ channelId }) {
  const { results, status, loadMore } = usePaginatedQuery(
    api.messages.listWithPagination,
    { channelId },
    { initialNumItems: 20 }
  );

  return (
    <div>
      {results.map(msg => <Message key={msg._id} {...msg} />)}
      {status === "CanLoadMore" && (
        <button onClick={() => loadMore(20)}>Load More</button>
      )}
    </div>
  );
}
```

### 1.2 複雑なフィルタリング

```typescript
export const advancedSearch = query({
  args: {
    filters: v.object({
      status: v.optional(v.union(
        v.literal("active"),
        v.literal("completed"),
        v.literal("archived")
      )),
      priority: v.optional(v.union(
        v.literal("low"),
        v.literal("medium"),
        v.literal("high")
      )),
      assigneeId: v.optional(v.id("users")),
      dueBefore: v.optional(v.number()),
      tags: v.optional(v.array(v.string())),
    }),
  },
  handler: async (ctx, args) => {
    let query = ctx.db.query("tasks");

    // インデックスを使用
    if (args.filters.assigneeId) {
      query = query.withIndex("by_assignee", (q) =>
        q.eq("assigneeId", args.filters.assigneeId)
      );
    }

    // フィルタ適用
    let results = await query.collect();

    if (args.filters.status) {
      results = results.filter(task => task.status === args.filters.status);
    }

    if (args.filters.priority) {
      results = results.filter(task => task.priority === args.filters.priority);
    }

    if (args.filters.dueBefore) {
      results = results.filter(task =>
        task.dueDate && task.dueDate < args.filters.dueBefore!
      );
    }

    if (args.filters.tags && args.filters.tags.length > 0) {
      results = results.filter(task =>
        args.filters.tags!.some(tag => task.tags.includes(tag))
      );
    }

    return results;
  },
});
```

### 1.3 集計とグループ化

```typescript
export const getTaskStatistics = query({
  args: { projectId: v.id("projects") },
  handler: async (ctx, args) => {
    const tasks = await ctx.db
      .query("tasks")
      .withIndex("by_project", (q) => q.eq("projectId", args.projectId))
      .collect();

    // ステータス別の集計
    const byStatus = tasks.reduce((acc, task) => {
      acc[task.status] = (acc[task.status] || 0) + 1;
      return acc;
    }, {} as Record<string, number>);

    // 優先度別の集計
    const byPriority = tasks.reduce((acc, task) => {
      acc[task.priority] = (acc[task.priority] || 0) + 1;
      return acc;
    }, {} as Record<string, number>);

    // 担当者別の集計
    const byAssignee = tasks.reduce((acc, task) => {
      if (task.assigneeId) {
        acc[task.assigneeId] = (acc[task.assigneeId] || 0) + 1;
      }
      return acc;
    }, {} as Record<string, number>);

    // 期限切れタスクのカウント
    const now = Date.now();
    const overdue = tasks.filter(task =>
      task.dueDate && task.dueDate < now && task.status !== "completed"
    ).length;

    return {
      total: tasks.length,
      byStatus,
      byPriority,
      byAssignee,
      overdue,
    };
  },
});
```

### 1.4 ジョインパターン

```typescript
// N+1問題を避けるパターン
export const getProjectWithDetails = query({
  args: { projectId: v.id("projects") },
  handler: async (ctx, args) => {
    const project = await ctx.db.get(args.projectId);
    if (!project) return null;

    // 並列でデータ取得
    const [tasks, members, comments] = await Promise.all([
      ctx.db
        .query("tasks")
        .withIndex("by_project", (q) => q.eq("projectId", args.projectId))
        .collect(),
      ctx.db
        .query("project_members")
        .withIndex("by_project", (q) => q.eq("projectId", args.projectId))
        .collect(),
      ctx.db
        .query("comments")
        .withIndex("by_project", (q) => q.eq("projectId", args.projectId))
        .order("desc")
        .take(10),
    ]);

    // メンバーのユーザー情報を取得
    const memberIds = members.map(m => m.userId);
    const users = await Promise.all(
      memberIds.map(id => ctx.db.get(id))
    );

    const membersWithDetails = members.map((member, i) => ({
      ...member,
      user: users[i],
    }));

    return {
      ...project,
      tasks,
      members: membersWithDetails,
      recentComments: comments,
    };
  },
});
```

## 2. トランザクションと並行制御

### 2.1 楽観的並行制御のベストプラクティス

```typescript
// 残高更新（コンフリクトが発生しやすい例）
export const updateBalance = mutation({
  args: {
    accountId: v.id("accounts"),
    amount: v.number(),
    type: v.union(v.literal("credit"), v.literal("debit")),
  },
  handler: async (ctx, args) => {
    const account = await ctx.db.get(args.accountId);
    if (!account) {
      throw new Error("Account not found");
    }

    const newBalance =
      args.type === "credit"
        ? account.balance + args.amount
        : account.balance - args.amount;

    // 残高チェック
    if (newBalance < 0) {
      throw new Error("Insufficient balance");
    }

    // 更新（コンフリクト時は自動リトライ）
    await ctx.db.patch(args.accountId, {
      balance: newBalance,
      lastUpdated: Date.now(),
    });

    // トランザクションログ
    await ctx.db.insert("transactions", {
      accountId: args.accountId,
      amount: args.amount,
      type: args.type,
      timestamp: Date.now(),
    });

    return newBalance;
  },
});
```

### 2.2 アトミックな操作のパターン

```typescript
// 在庫管理
export const purchaseItem = mutation({
  args: {
    itemId: v.id("items"),
    quantity: v.number(),
    userId: v.id("users"),
  },
  handler: async (ctx, args) => {
    // 在庫確認
    const item = await ctx.db.get(args.itemId);
    if (!item) {
      throw new Error("Item not found");
    }

    if (item.stock < args.quantity) {
      throw new Error("Insufficient stock");
    }

    // ユーザーの残高確認
    const user = await ctx.db.get(args.userId);
    if (!user) {
      throw new Error("User not found");
    }

    const totalPrice = item.price * args.quantity;
    if (user.balance < totalPrice) {
      throw new Error("Insufficient balance");
    }

    // すべての操作をアトミックに実行
    await ctx.db.patch(args.itemId, {
      stock: item.stock - args.quantity,
    });

    await ctx.db.patch(args.userId, {
      balance: user.balance - totalPrice,
    });

    const orderId = await ctx.db.insert("orders", {
      userId: args.userId,
      itemId: args.itemId,
      quantity: args.quantity,
      totalPrice,
      status: "completed",
      createdAt: Date.now(),
    });

    return orderId;
  },
});
```

### 2.3 長時間実行処理のパターン

```typescript
// Actionを使った長時間処理
export const processBatch = action({
  args: { batchId: v.id("batches") },
  handler: async (ctx, args) => {
    // バッチデータ取得
    const batch = await ctx.runQuery(api.batches.get, {
      batchId: args.batchId,
    });

    // 進捗更新
    await ctx.runMutation(api.batches.updateStatus, {
      batchId: args.batchId,
      status: "processing",
    });

    try {
      // 各アイテムを処理
      for (let i = 0; i < batch.items.length; i++) {
        const item = batch.items[i];

        // 外部API呼び出し
        const result = await fetch("https://api.example.com/process", {
          method: "POST",
          body: JSON.stringify(item),
        });

        // 結果を保存
        await ctx.runMutation(api.batches.updateItem, {
          batchId: args.batchId,
          itemIndex: i,
          result: await result.json(),
        });

        // 進捗更新
        await ctx.runMutation(api.batches.updateProgress, {
          batchId: args.batchId,
          progress: ((i + 1) / batch.items.length) * 100,
        });
      }

      // 完了
      await ctx.runMutation(api.batches.updateStatus, {
        batchId: args.batchId,
        status: "completed",
      });
    } catch (error) {
      // エラー処理
      await ctx.runMutation(api.batches.updateStatus, {
        batchId: args.batchId,
        status: "failed",
        error: error.message,
      });

      throw error;
    }
  },
});
```

## 3. リアルタイム機能の最適化

### 3.1 選択的サブスクリプション

```typescript
// 必要なデータのみをサブスクライブ
export const getChannelMessages = query({
  args: {
    channelId: v.id("channels"),
    limit: v.number(),
  },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("messages")
      .withIndex("by_channel_time", (q) =>
        q.eq("channelId", args.channelId)
      )
      .order("desc")
      .take(args.limit);
  },
});

// クライアント側
function ChannelView({ channelId }) {
  // 最新50件のみをリアルタイム購読
  const messages = useQuery(api.messages.getChannelMessages, {
    channelId,
    limit: 50,
  });

  return <MessageList messages={messages} />;
}
```

### 3.2 デバウンスとスロットリング

```typescript
// クライアント側でのデバウンス
import { useMutation } from "convex/react";
import { useDebounce } from "use-debounce";

function SearchBox() {
  const [searchTerm, setSearchTerm] = useState("");
  const [debouncedSearch] = useDebounce(searchTerm, 300);

  const results = useQuery(
    api.search.query,
    debouncedSearch ? { term: debouncedSearch } : "skip"
  );

  return (
    <div>
      <input
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
      />
      {results?.map(r => <div key={r._id}>{r.title}</div>)}
    </div>
  );
}
```

### 3.3 プレゼンス（オンライン状態）の実装

```typescript
// convex/presence.ts
export const updatePresence = mutation({
  args: {
    channelId: v.id("channels"),
    status: v.union(v.literal("online"), v.literal("away")),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Unauthenticated");

    const user = await getUserByIdentity(ctx, identity);

    // 既存のプレゼンスを更新または作成
    const existing = await ctx.db
      .query("presence")
      .withIndex("by_user_channel", (q) =>
        q.eq("userId", user._id).eq("channelId", args.channelId)
      )
      .unique();

    if (existing) {
      await ctx.db.patch(existing._id, {
        status: args.status,
        lastSeen: Date.now(),
      });
    } else {
      await ctx.db.insert("presence", {
        userId: user._id,
        channelId: args.channelId,
        status: args.status,
        lastSeen: Date.now(),
      });
    }
  },
});

// 定期的なクリーンアップ（Cron）
export const cleanupStalePresence = internalMutation({
  handler: async (ctx) => {
    const staleThreshold = Date.now() - 5 * 60 * 1000; // 5分

    const stalePresence = await ctx.db
      .query("presence")
      .filter((q) => q.lt(q.field("lastSeen"), staleThreshold))
      .collect();

    await Promise.all(
      stalePresence.map(p => ctx.db.delete(p._id))
    );
  },
});
```

## 4. ファイルストレージの実践

### 4.1 画像の最適化とサムネイル生成

```typescript
// convex/images.ts
export const uploadImage = action({
  args: {
    file: v.object({
      name: v.string(),
      type: v.string(),
      size: v.number(),
    }),
  },
  handler: async (ctx, args) => {
    // 1. アップロードURL生成
    const uploadUrl = await ctx.runMutation(
      api.storage.generateUploadUrl
    );

    // 画像の検証はクライアント側で実施済み想定

    // 2. メタデータ保存とサムネイル生成をスケジュール
    const imageId = await ctx.runMutation(api.images.createRecord, {
      name: args.file.name,
      type: args.file.type,
      size: args.file.size,
      status: "processing",
    });

    return { uploadUrl, imageId };
  },
});

// サムネイル生成（Action）
export const generateThumbnail = action({
  args: { imageId: v.id("images") },
  handler: async (ctx, args) => {
    const image = await ctx.runQuery(api.images.get, {
      imageId: args.imageId,
    });

    // 画像をダウンロード
    const imageUrl = await ctx.runQuery(api.storage.getUrl, {
      storageId: image.storageId,
    });

    const imageData = await fetch(imageUrl);
    const buffer = await imageData.arrayBuffer();

    // サムネイル生成（例：外部APIを使用）
    const thumbnail = await fetch("https://image-api.example.com/resize", {
      method: "POST",
      headers: { "Content-Type": "image/jpeg" },
      body: buffer,
    });

    // サムネイルをアップロード
    const thumbnailUploadUrl = await ctx.runMutation(
      api.storage.generateUploadUrl
    );

    const thumbnailUpload = await fetch(thumbnailUploadUrl, {
      method: "POST",
      body: await thumbnail.blob(),
    });

    const { storageId: thumbnailStorageId } = await thumbnailUpload.json();

    // レコード更新
    await ctx.runMutation(api.images.update, {
      imageId: args.imageId,
      thumbnailStorageId,
      status: "ready",
    });
  },
});
```

### 4.2 ファイルアクセス制御

```typescript
export const getSecureFileUrl = query({
  args: { fileId: v.id("files") },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Unauthenticated");
    }

    const file = await ctx.db.get(args.fileId);
    if (!file) {
      throw new Error("File not found");
    }

    const user = await getUserByIdentity(ctx, identity);

    // アクセス権限チェック
    const hasAccess = await checkFileAccess(ctx, file, user);
    if (!hasAccess) {
      throw new Error("Access denied");
    }

    // 一時的なURLを生成（有効期限付き）
    return await ctx.storage.getUrl(file.storageId);
  },
});

async function checkFileAccess(
  ctx: QueryCtx,
  file: Doc<"files">,
  user: Doc<"users">
): Promise<boolean> {
  // ファイルのオーナーはアクセス可能
  if (file.ownerId === user._id) {
    return true;
  }

  // 共有設定を確認
  const share = await ctx.db
    .query("file_shares")
    .withIndex("by_file_user", (q) =>
      q.eq("fileId", file._id).eq("userId", user._id)
    )
    .unique();

  if (share && share.expiresAt > Date.now()) {
    return true;
  }

  // プロジェクトメンバーはアクセス可能
  if (file.projectId) {
    const membership = await ctx.db
      .query("project_members")
      .withIndex("by_project_user", (q) =>
        q.eq("projectId", file.projectId).eq("userId", user._id)
      )
      .unique();

    if (membership) {
      return true;
    }
  }

  return false;
}
```

## 5. 認証の高度な実装

### 5.1 マルチテナント認証

```typescript
// convex/schema.ts
export default defineSchema({
  organizations: defineTable({
    name: v.string(),
    slug: v.string(),
    settings: v.object({
      // 組織固有の設定
    }),
  }).index("by_slug", ["slug"]),

  organization_members: defineTable({
    organizationId: v.id("organizations"),
    userId: v.id("users"),
    role: v.union(
      v.literal("owner"),
      v.literal("admin"),
      v.literal("member")
    ),
  })
    .index("by_org", ["organizationId"])
    .index("by_user", ["userId"])
    .index("by_org_user", ["organizationId", "userId"]),
});

// convex/organizations.ts
export const getCurrentOrganization = query({
  args: { orgSlug: v.string() },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Unauthenticated");
    }

    const user = await getUserByIdentity(ctx, identity);

    const org = await ctx.db
      .query("organizations")
      .withIndex("by_slug", (q) => q.eq("slug", args.orgSlug))
      .unique();

    if (!org) {
      throw new Error("Organization not found");
    }

    const membership = await ctx.db
      .query("organization_members")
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
```

### 5.2 招待システム

```typescript
export const inviteUser = mutation({
  args: {
    organizationId: v.id("organizations"),
    email: v.string(),
    role: v.union(v.literal("admin"), v.literal("member")),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Unauthenticated");
    }

    const user = await getUserByIdentity(ctx, identity);

    // 権限チェック（admin以上）
    const membership = await ctx.db
      .query("organization_members")
      .withIndex("by_org_user", (q) =>
        q.eq("organizationId", args.organizationId).eq("userId", user._id)
      )
      .unique();

    if (!membership || (membership.role !== "admin" && membership.role !== "owner")) {
      throw new Error("Insufficient permissions");
    }

    // 招待トークン生成
    const token = crypto.randomUUID();
    const expiresAt = Date.now() + 7 * 24 * 60 * 60 * 1000; // 7日間

    const invitationId = await ctx.db.insert("invitations", {
      organizationId: args.organizationId,
      email: args.email,
      role: args.role,
      token,
      expiresAt,
      invitedBy: user._id,
      status: "pending",
    });

    // メール送信をスケジュール
    await ctx.scheduler.runAfter(0, internal.emails.sendInvitation, {
      invitationId,
    });

    return invitationId;
  },
});

export const acceptInvitation = mutation({
  args: { token: v.string() },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Unauthenticated");
    }

    const user = await getUserByIdentity(ctx, identity);

    const invitation = await ctx.db
      .query("invitations")
      .withIndex("by_token", (q) => q.eq("token", args.token))
      .unique();

    if (!invitation) {
      throw new Error("Invalid invitation");
    }

    if (invitation.expiresAt < Date.now()) {
      throw new Error("Invitation expired");
    }

    if (invitation.status !== "pending") {
      throw new Error("Invitation already processed");
    }

    if (user.email !== invitation.email) {
      throw new Error("Email mismatch");
    }

    // メンバーシップ作成
    await ctx.db.insert("organization_members", {
      organizationId: invitation.organizationId,
      userId: user._id,
      role: invitation.role,
    });

    // 招待ステータス更新
    await ctx.db.patch(invitation._id, {
      status: "accepted",
      acceptedAt: Date.now(),
    });

    return invitation.organizationId;
  },
});
```

## 6. パフォーマンスチューニング

### 6.1 インデックス最適化

```typescript
// 悪い例：フルスキャン
export const slowQuery = query({
  handler: async (ctx) => {
    const allTasks = await ctx.db.query("tasks").collect();
    return allTasks.filter(t => t.status === "active");
  },
});

// 良い例：インデックス使用
export const fastQuery = query({
  handler: async (ctx) => {
    return await ctx.db
      .query("tasks")
      .withIndex("by_status", (q) => q.eq("status", "active"))
      .collect();
  },
});

// スキーマでインデックス定義
export default defineSchema({
  tasks: defineTable({
    status: v.string(),
    title: v.string(),
  }).index("by_status", ["status"]),
});
```

### 6.2 クエリ結果のキャッシング

```typescript
// サーバー側でのメモ化
const expensiveComputation = async (ctx: QueryCtx, projectId: Id<"projects">) => {
  // 複雑な計算...
  const tasks = await ctx.db
    .query("tasks")
    .withIndex("by_project", (q) => q.eq("projectId", projectId))
    .collect();

  // 集計処理
  return tasks.reduce((acc, task) => {
    // 複雑な集計ロジック...
    return acc;
  }, {});
};

// 結果をテーブルに保存してキャッシュ
export const getProjectStats = query({
  args: { projectId: v.id("projects") },
  handler: async (ctx, args) => {
    // キャッシュを確認
    const cached = await ctx.db
      .query("project_stats_cache")
      .withIndex("by_project", (q) => q.eq("projectId", args.projectId))
      .unique();

    const cacheAge = Date.now() - (cached?.updatedAt || 0);
    const cacheMaxAge = 5 * 60 * 1000; // 5分

    if (cached && cacheAge < cacheMaxAge) {
      return cached.stats;
    }

    // キャッシュミス：再計算
    const stats = await expensiveComputation(ctx, args.projectId);

    // キャッシュ更新
    if (cached) {
      await ctx.db.patch(cached._id, {
        stats,
        updatedAt: Date.now(),
      });
    } else {
      await ctx.db.insert("project_stats_cache", {
        projectId: args.projectId,
        stats,
        updatedAt: Date.now(),
      });
    }

    return stats;
  },
});
```

### 6.3 バッチ処理

```typescript
// 複数のIDを一度に取得
export const batchGetUsers = query({
  args: { userIds: v.array(v.id("users")) },
  handler: async (ctx, args) => {
    const users = await Promise.all(
      args.userIds.map(id => ctx.db.get(id))
    );

    return users.filter(u => u !== null);
  },
});

// クライアント側でのバッチング
function UserList({ userIds }: { userIds: Id<"users">[] }) {
  // 個別にクエリするのではなく、まとめて取得
  const users = useQuery(api.users.batchGetUsers, { userIds });

  return (
    <div>
      {users?.map(user => <UserCard key={user._id} user={user} />)}
    </div>
  );
}
```

## 7. エラーハンドリング

### 7.1 カスタムエラークラス

```typescript
// convex/errors.ts
export class ConvexError extends Error {
  constructor(message: string, public code: string, public statusCode: number = 400) {
    super(message);
    this.name = "ConvexError";
  }
}

export class NotFoundError extends ConvexError {
  constructor(resource: string) {
    super(`${resource} not found`, "NOT_FOUND", 404);
  }
}

export class UnauthorizedError extends ConvexError {
  constructor(message: string = "Unauthorized") {
    super(message, "UNAUTHORIZED", 401);
  }
}

export class ValidationError extends ConvexError {
  constructor(message: string) {
    super(message, "VALIDATION_ERROR", 400);
  }
}

// 使用例
export const deleteTask = mutation({
  args: { taskId: v.id("tasks") },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new UnauthorizedError();
    }

    const task = await ctx.db.get(args.taskId);
    if (!task) {
      throw new NotFoundError("Task");
    }

    const user = await getUserByIdentity(ctx, identity);
    if (task.ownerId !== user._id) {
      throw new UnauthorizedError("You don't have permission to delete this task");
    }

    await ctx.db.delete(args.taskId);
  },
});
```

### 7.2 クライアント側のエラーハンドリング

```typescript
import { useMutation } from "convex/react";
import { toast } from "react-hot-toast";

function TaskActions({ taskId }) {
  const deleteTask = useMutation(api.tasks.deleteTask);

  const handleDelete = async () => {
    try {
      await deleteTask({ taskId });
      toast.success("Task deleted successfully");
    } catch (error) {
      if (error.message.includes("NOT_FOUND")) {
        toast.error("Task not found");
      } else if (error.message.includes("UNAUTHORIZED")) {
        toast.error("You don't have permission to delete this task");
      } else {
        toast.error("Failed to delete task");
        console.error(error);
      }
    }
  };

  return <button onClick={handleDelete}>Delete</button>;
}
```

## 8. テスト戦略

### 8.1 ユニットテスト

```typescript
// convex/tasks.test.ts
import { convexTest } from "convex-test";
import { expect, test, describe } from "vitest";
import schema from "./schema";
import { api } from "./_generated/api";

describe("tasks", () => {
  test("create and list tasks", async () => {
    const t = convexTest(schema);

    // タスク作成
    const taskId = await t.mutation(api.tasks.create, {
      text: "Test task",
      priority: "high",
    });

    expect(taskId).toBeDefined();

    // タスク一覧取得
    const tasks = await t.query(api.tasks.list);

    expect(tasks).toHaveLength(1);
    expect(tasks[0].text).toBe("Test task");
    expect(tasks[0].priority).toBe("high");
  });

  test("toggle task completion", async () => {
    const t = convexTest(schema);

    const taskId = await t.mutation(api.tasks.create, {
      text: "Test task",
      priority: "low",
    });

    // 完了状態を切り替え
    await t.mutation(api.tasks.toggle, { taskId });

    const task = await t.query(api.tasks.get, { taskId });
    expect(task.completed).toBe(true);

    // もう一度切り替え
    await t.mutation(api.tasks.toggle, { taskId });

    const task2 = await t.query(api.tasks.get, { taskId });
    expect(task2.completed).toBe(false);
  });
});
```

### 8.2 統合テスト

```typescript
// convex/integration.test.ts
test("complete user workflow", async () => {
  const t = convexTest(schema);

  // 1. ユーザー作成
  const userId = await t.mutation(api.users.create, {
    name: "Test User",
    email: "test@example.com",
  });

  // 2. プロジェクト作成
  const projectId = await t.mutation(api.projects.create, {
    name: "Test Project",
    ownerId: userId,
  });

  // 3. タスク作成
  const taskId = await t.mutation(api.tasks.create, {
    projectId,
    text: "Test task",
    assigneeId: userId,
  });

  // 4. タスク完了
  await t.mutation(api.tasks.complete, { taskId });

  // 5. プロジェクト統計確認
  const stats = await t.query(api.projects.getStats, { projectId });

  expect(stats.total).toBe(1);
  expect(stats.completed).toBe(1);
  expect(stats.completionRate).toBe(100);
});
```

## 9. 本番環境のベストプラクティス

### 9.1 ロギングとモニタリング

```typescript
// convex/logging.ts
export const logEvent = internalMutation({
  args: {
    level: v.union(
      v.literal("info"),
      v.literal("warn"),
      v.literal("error")
    ),
    message: v.string(),
    metadata: v.optional(v.any()),
  },
  handler: async (ctx, args) => {
    await ctx.db.insert("logs", {
      level: args.level,
      message: args.message,
      metadata: args.metadata,
      timestamp: Date.now(),
    });

    // 外部サービスにも送信（オプション）
    if (args.level === "error") {
      await ctx.scheduler.runAfter(
        0,
        internal.integrations.sendToSentry,
        args
      );
    }
  },
});

// 使用例
export const criticalOperation = mutation({
  handler: async (ctx, args) => {
    try {
      // 処理...

      await ctx.scheduler.runAfter(0, internal.logging.logEvent, {
        level: "info",
        message: "Critical operation completed",
        metadata: { args },
      });
    } catch (error) {
      await ctx.scheduler.runAfter(0, internal.logging.logEvent, {
        level: "error",
        message: "Critical operation failed",
        metadata: { error: error.message, args },
      });

      throw error;
    }
  },
});
```

### 9.2 レート制限

```typescript
// convex/rateLimit.ts
export const checkRateLimit = async (
  ctx: QueryCtx | MutationCtx,
  userId: Id<"users">,
  action: string,
  limit: number,
  windowMs: number
): Promise<boolean> => {
  const windowStart = Date.now() - windowMs;

  const recentActions = await ctx.db
    .query("rate_limits")
    .withIndex("by_user_action_time", (q) =>
      q.eq("userId", userId).eq("action", action).gt("timestamp", windowStart)
    )
    .collect();

  if (recentActions.length >= limit) {
    return false;
  }

  await ctx.db.insert("rate_limits", {
    userId,
    action,
    timestamp: Date.now(),
  });

  return true;
};

// 使用例
export const sendMessage = mutation({
  args: { content: v.string() },
  handler: async (ctx, args) => {
    const user = await getCurrentUser(ctx);

    // レート制限チェック（10メッセージ/分）
    const allowed = await checkRateLimit(
      ctx,
      user._id,
      "send_message",
      10,
      60 * 1000
    );

    if (!allowed) {
      throw new Error("Rate limit exceeded. Please try again later.");
    }

    // メッセージ送信
    await ctx.db.insert("messages", {
      userId: user._id,
      content: args.content,
      timestamp: Date.now(),
    });
  },
});
```

### 9.3 データバックアップ

```bash
# 定期的なバックアップ
npx convex export --path ./backups/$(date +%Y%m%d_%H%M%S).zip

# リストア
npx convex import --path ./backups/20240101_120000.zip
```

### 9.4 環境別設定

```typescript
// convex/config.ts
export const getConfig = () => {
  const isProd = process.env.CONVEX_CLOUD_URL?.includes(".convex.cloud");
  const isStaging = process.env.CONVEX_CLOUD_URL?.includes("staging");

  return {
    environment: isProd ? "production" : isStaging ? "staging" : "development",
    features: {
      enableDebugLogs: !isProd,
      enableAnalytics: isProd || isStaging,
      enableEmailNotifications: isProd,
    },
    limits: {
      maxUploadSize: isProd ? 10 * 1024 * 1024 : 5 * 1024 * 1024, // 10MB vs 5MB
      rateLimit: isProd ? 100 : 1000, // より厳しい制限を本番で
    },
  };
};
```

## 💭 学習のポイント

このセクションを学習した後、以下を理解しているか確認してください：

- [ ] 効率的なクエリパターンを実装できる
- [ ] トランザクションを正しく扱える
- [ ] リアルタイム機能を最適化できる
- [ ] ファイルストレージを安全に扱える
- [ ] 認証・認可を適切に実装できる
- [ ] パフォーマンス問題を特定・解決できる
- [ ] エラーハンドリングを実装できる
- [ ] テストを書ける
- [ ] 本番環境のベストプラクティスを適用できる

## 📚 次のステップ

各機能の詳細を理解したら、実際にハンズオンプロジェクトで手を動かしましょう：

→ **次のドキュメント**: `06_hands_on_beginner.md`
