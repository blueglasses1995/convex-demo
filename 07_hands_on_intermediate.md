# Convex: 中級ハンズオン

このハンズオンでは、より実践的な機能を実装します。

## 🎯 学習目標

- 認証システムの実装
- ファイルアップロード機能
- リアルタイムチャット
- スケジューリング機能

## プロジェクト1: ユーザー認証システム

### 所要時間: 3-4時間

### 使用技術
- Convex
- Clerk（認証プロバイダー）
- Next.js

### ステップ1: Clerkのセットアップ

```bash
npm install @clerk/nextjs
```

Clerkアカウント作成: https://clerk.com

```typescript
// app/layout.tsx
import { ClerkProvider } from "@clerk/nextjs";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <ClerkProvider>
      <html lang="ja">
        <body>
          <ConvexClientProvider>{children}</ConvexClientProvider>
        </body>
      </html>
    </ClerkProvider>
  );
}
```

```bash
# .env.local
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
CONVEX_DEPLOYMENT=...
NEXT_PUBLIC_CONVEX_URL=...
```

### ステップ2: Convex + Clerk統合

```typescript
// convex/schema.ts
export default defineSchema({
  users: defineTable({
    tokenIdentifier: v.string(),
    email: v.string(),
    name: v.string(),
    imageUrl: v.optional(v.string()),
    bio: v.optional(v.string()),
    createdAt: v.number(),
  }).index("by_token", ["tokenIdentifier"]),

  posts: defineTable({
    authorId: v.id("users"),
    content: v.string(),
    imageUrl: v.optional(v.string()),
    likes: v.number(),
    createdAt: v.number(),
  }).index("by_author", ["authorId", "createdAt"]),

  follows: defineTable({
    followerId: v.id("users"),
    followingId: v.id("users"),
    createdAt: v.number(),
  })
    .index("by_follower", ["followerId"])
    .index("by_following", ["followingId"])
    .index("by_follower_following", ["followerId", "followingId"]),
});
```

### ステップ3: ユーザー管理関数

```typescript
// convex/users.ts
import { v } from "convex/values";
import { mutation, query } from "./_generated/server";

// 現在のユーザー取得
export const current = query({
  handler: async (ctx) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      return null;
    }

    const user = await ctx.db
      .query("users")
      .withIndex("by_token", (q) =>
        q.eq("tokenIdentifier", identity.tokenIdentifier)
      )
      .unique();

    return user;
  },
});

// ユーザー情報を保存・更新
export const store = mutation({
  handler: async (ctx) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Unauthenticated");
    }

    const existing = await ctx.db
      .query("users")
      .withIndex("by_token", (q) =>
        q.eq("tokenIdentifier", identity.tokenIdentifier)
      )
      .unique();

    if (existing) {
      // 既存ユーザーの情報を更新
      await ctx.db.patch(existing._id, {
        name: identity.name ?? existing.name,
        email: identity.email ?? existing.email,
        imageUrl: identity.pictureUrl ?? existing.imageUrl,
      });
      return existing._id;
    }

    // 新規ユーザー作成
    const userId = await ctx.db.insert("users", {
      tokenIdentifier: identity.tokenIdentifier,
      name: identity.name ?? "Anonymous",
      email: identity.email ?? "",
      imageUrl: identity.pictureUrl,
      createdAt: Date.now(),
    });

    return userId;
  },
});

// プロフィール更新
export const updateProfile = mutation({
  args: {
    name: v.optional(v.string()),
    bio: v.optional(v.string()),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Unauthenticated");
    }

    const user = await ctx.db
      .query("users")
      .withIndex("by_token", (q) =>
        q.eq("tokenIdentifier", identity.tokenIdentifier)
      )
      .unique();

    if (!user) {
      throw new Error("User not found");
    }

    await ctx.db.patch(user._id, {
      ...(args.name && { name: args.name }),
      ...(args.bio && { bio: args.bio }),
    });
  },
});

// ユーザー検索
export const search = query({
  args: { query: v.string() },
  handler: async (ctx, args) => {
    const users = await ctx.db.query("users").collect();

    return users.filter(
      (user) =>
        user.name.toLowerCase().includes(args.query.toLowerCase()) ||
        user.email.toLowerCase().includes(args.query.toLowerCase())
    );
  },
});
```

### ステップ4: フォロー機能

```typescript
// convex/follows.ts
import { v } from "convex/values";
import { mutation, query } from "./_generated/server";
import { getUserByIdentity } from "./lib/auth";

// フォロー
export const follow = mutation({
  args: { userId: v.id("users") },
  handler: async (ctx, args) => {
    const currentUser = await getUserByIdentity(ctx);

    if (currentUser._id === args.userId) {
      throw new Error("Cannot follow yourself");
    }

    const existing = await ctx.db
      .query("follows")
      .withIndex("by_follower_following", (q) =>
        q.eq("followerId", currentUser._id).eq("followingId", args.userId)
      )
      .unique();

    if (existing) {
      throw new Error("Already following");
    }

    await ctx.db.insert("follows", {
      followerId: currentUser._id,
      followingId: args.userId,
      createdAt: Date.now(),
    });
  },
});

// アンフォロー
export const unfollow = mutation({
  args: { userId: v.id("users") },
  handler: async (ctx, args) => {
    const currentUser = await getUserByIdentity(ctx);

    const follow = await ctx.db
      .query("follows")
      .withIndex("by_follower_following", (q) =>
        q.eq("followerId", currentUser._id).eq("followingId", args.userId)
      )
      .unique();

    if (!follow) {
      throw new Error("Not following");
    }

    await ctx.db.delete(follow._id);
  },
});

// フォロー状態確認
export const isFollowing = query({
  args: { userId: v.id("users") },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      return false;
    }

    const currentUser = await getUserByIdentity(ctx);

    const follow = await ctx.db
      .query("follows")
      .withIndex("by_follower_following", (q) =>
        q.eq("followerId", currentUser._id).eq("followingId", args.userId)
      )
      .unique();

    return !!follow;
  },
});

// フォロワー数
export const followerCount = query({
  args: { userId: v.id("users") },
  handler: async (ctx, args) => {
    const followers = await ctx.db
      .query("follows")
      .withIndex("by_following", (q) => q.eq("followingId", args.userId))
      .collect();

    return followers.length;
  },
});

// フォロー中の数
export const followingCount = query({
  args: { userId: v.id("users") },
  handler: async (ctx, args) => {
    const following = await ctx.db
      .query("follows")
      .withIndex("by_follower", (q) => q.eq("followerId", args.userId))
      .collect();

    return following.length;
  },
});
```

## プロジェクト2: ファイルアップロード機能

### 所要時間: 2-3時間

### ステップ1: スキーマ

```typescript
// convex/schema.ts（追加）
files: defineTable({
  storageId: v.string(),
  name: v.string(),
  type: v.string(),
  size: v.number(),
  uploadedBy: v.id("users"),
  uploadedAt: v.number(),
}).index("by_user", ["uploadedBy", "uploadedAt"]),
```

### ステップ2: アップロード関数

```typescript
// convex/files.ts
import { v } from "convex/values";
import { mutation, query } from "./_generated/server";
import { getUserByIdentity } from "./lib/auth";

// アップロードURL生成
export const generateUploadUrl = mutation({
  handler: async (ctx) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Unauthenticated");
    }

    return await ctx.storage.generateUploadUrl();
  },
});

// ファイルメタデータ保存
export const saveFile = mutation({
  args: {
    storageId: v.string(),
    name: v.string(),
    type: v.string(),
    size: v.number(),
  },
  handler: async (ctx, args) => {
    const user = await getUserByIdentity(ctx);

    const fileId = await ctx.db.insert("files", {
      storageId: args.storageId,
      name: args.name,
      type: args.type,
      size: args.size,
      uploadedBy: user._id,
      uploadedAt: Date.now(),
    });

    return fileId;
  },
});

// ファイル一覧取得
export const list = query({
  handler: async (ctx) => {
    const user = await getUserByIdentity(ctx);

    const files = await ctx.db
      .query("files")
      .withIndex("by_user", (q) => q.eq("uploadedBy", user._id))
      .order("desc")
      .collect();

    return await Promise.all(
      files.map(async (file) => ({
        ...file,
        url: await ctx.storage.getUrl(file.storageId),
      }))
    );
  },
});

// ファイル削除
export const deleteFile = mutation({
  args: { fileId: v.id("files") },
  handler: async (ctx, args) => {
    const user = await getUserByIdentity(ctx);

    const file = await ctx.db.get(args.fileId);
    if (!file) {
      throw new Error("File not found");
    }

    if (file.uploadedBy !== user._id) {
      throw new Error("Unauthorized");
    }

    await ctx.storage.delete(file.storageId);
    await ctx.db.delete(args.fileId);
  },
});
```

### ステップ3: Reactコンポーネント

```typescript
// components/FileUpload.tsx
"use client";

import { useMutation, useQuery } from "convex/react";
import { api } from "../convex/_generated/api";
import { useState } from "react";

export function FileUpload() {
  const [isUploading, setIsUploading] = useState(false);
  const generateUploadUrl = useMutation(api.files.generateUploadUrl);
  const saveFile = useMutation(api.files.saveFile);
  const files = useQuery(api.files.list);
  const deleteFile = useMutation(api.files.deleteFile);

  const handleUpload = async (e: React.ChangeEvent<HTMLInputElement>) => {
    const file = e.target.files?.[0];
    if (!file) return;

    setIsUploading(true);

    try {
      // 1. アップロードURL取得
      const uploadUrl = await generateUploadUrl();

      // 2. ファイルアップロード
      const result = await fetch(uploadUrl, {
        method: "POST",
        headers: { "Content-Type": file.type },
        body: file,
      });

      const { storageId } = await result.json();

      // 3. メタデータ保存
      await saveFile({
        storageId,
        name: file.name,
        type: file.type,
        size: file.size,
      });
    } finally {
      setIsUploading(false);
    }
  };

  return (
    <div>
      <div className="mb-4">
        <label className="block mb-2">
          <span className="sr-only">Choose file</span>
          <input
            type="file"
            onChange={handleUpload}
            disabled={isUploading}
            className="block w-full text-sm text-gray-500
              file:mr-4 file:py-2 file:px-4
              file:rounded-full file:border-0
              file:text-sm file:font-semibold
              file:bg-blue-50 file:text-blue-700
              hover:file:bg-blue-100"
          />
        </label>
        {isUploading && <p>Uploading...</p>}
      </div>

      <div className="grid grid-cols-2 md:grid-cols-3 gap-4">
        {files?.map((file) => (
          <div key={file._id} className="border rounded p-4">
            {file.type.startsWith("image/") && (
              <img
                src={file.url!}
                alt={file.name}
                className="w-full h-32 object-cover mb-2"
              />
            )}
            <p className="text-sm truncate">{file.name}</p>
            <p className="text-xs text-gray-500">
              {(file.size / 1024).toFixed(1)} KB
            </p>
            <button
              onClick={() => deleteFile({ fileId: file._id })}
              className="text-red-500 text-sm mt-2"
            >
              Delete
            </button>
          </div>
        ))}
      </div>
    </div>
  );
}
```

## プロジェクト3: リアルタイムチャットアプリ

### 所要時間: 4-5時間

### 機能要件
- [ ] チャンネル作成
- [ ] メッセージ送信
- [ ] リアルタイム更新
- [ ] オンラインユーザー表示
- [ ] タイピングインジケーター

### 完全な実装は `hands-on-projects/chat-app/` を参照

### 主要な実装ポイント

```typescript
// convex/messages.ts
export const send = mutation({
  args: {
    channelId: v.id("channels"),
    content: v.string(),
  },
  handler: async (ctx, args) => {
    const user = await getUserByIdentity(ctx);

    const messageId = await ctx.db.insert("messages", {
      channelId: args.channelId,
      authorId: user._id,
      content: args.content,
      timestamp: Date.now(),
    });

    // タイピング状態をクリア
    await ctx.db
      .query("typing")
      .withIndex("by_user_channel", (q) =>
        q.eq("userId", user._id).eq("channelId", args.channelId)
      )
      .collect()
      .then((results) =>
        Promise.all(results.map((r) => ctx.db.delete(r._id)))
      );

    return messageId;
  },
});

// タイピングインジケーター
export const setTyping = mutation({
  args: {
    channelId: v.id("channels"),
    isTyping: v.boolean(),
  },
  handler: async (ctx, args) => {
    const user = await getUserByIdentity(ctx);

    const existing = await ctx.db
      .query("typing")
      .withIndex("by_user_channel", (q) =>
        q.eq("userId", user._id).eq("channelId", args.channelId)
      )
      .unique();

    if (args.isTyping) {
      if (existing) {
        await ctx.db.patch(existing._id, {
          lastTyped: Date.now(),
        });
      } else {
        await ctx.db.insert("typing", {
          userId: user._id,
          channelId: args.channelId,
          lastTyped: Date.now(),
        });
      }
    } else if (existing) {
      await ctx.db.delete(existing._id);
    }
  },
});

export const getTypingUsers = query({
  args: { channelId: v.id("channels") },
  handler: async (ctx, args) => {
    const threshold = Date.now() - 3000; // 3秒以内

    const typing = await ctx.db
      .query("typing")
      .withIndex("by_channel", (q) => q.eq("channelId", args.channelId))
      .filter((q) => q.gt(q.field("lastTyped"), threshold))
      .collect();

    const users = await Promise.all(
      typing.map((t) => ctx.db.get(t.userId))
    );

    return users.filter((u) => u !== null);
  },
});
```

## プロジェクト4: スケジューリング機能

### 所要時間: 2時間

### ステップ1: Cron Jobs

```typescript
// convex/crons.ts
import { cronJobs } from "convex/server";
import { internal } from "./_generated/api";

const crons = cronJobs();

// 毎日午前0時にデータクリーンアップ
crons.daily(
  "daily cleanup",
  { hourUTC: 0, minuteUTC: 0 },
  internal.cleanup.dailyCleanup
);

// 5分ごとにリマインダーチェック
crons.interval(
  "check reminders",
  { minutes: 5 },
  internal.reminders.check
);

export default crons;
```

### ステップ2: リマインダーシステム

```typescript
// convex/reminders.ts
import { v } from "convex/values";
import { internalMutation, mutation, query } from "./_generated/server";

export const create = mutation({
  args: {
    title: v.string(),
    scheduledFor: v.number(),
  },
  handler: async (ctx, args) => {
    const user = await getUserByIdentity(ctx);

    const reminderId = await ctx.db.insert("reminders", {
      userId: user._id,
      title: args.title,
      scheduledFor: args.scheduledFor,
      status: "pending",
      createdAt: Date.now(),
    });

    // スケジュール実行
    await ctx.scheduler.runAt(
      args.scheduledFor,
      internal.reminders.send,
      { reminderId }
    );

    return reminderId;
  },
});

export const send = internalMutation({
  args: { reminderId: v.id("reminders") },
  handler: async (ctx, args) => {
    const reminder = await ctx.db.get(args.reminderId);
    if (!reminder) return;

    // 通知送信ロジック
    // ...

    await ctx.db.patch(args.reminderId, {
      status: "sent",
    });
  },
});

export const check = internalMutation({
  handler: async (ctx) => {
    const now = Date.now();
    const pending = await ctx.db
      .query("reminders")
      .filter((q) =>
        q.and(
          q.eq(q.field("status"), "pending"),
          q.lte(q.field("scheduledFor"), now)
        )
      )
      .collect();

    await Promise.all(
      pending.map((r) =>
        ctx.scheduler.runAfter(0, internal.reminders.send, {
          reminderId: r._id,
        })
      )
    );
  },
});
```

## 💭 学習のポイント

### 認証
- Clerk統合による簡単な認証実装
- `ctx.auth.getUserIdentity()` でユーザー情報取得
- トークンベースの認証

### ファイルストレージ
- `ctx.storage` APIの使用
- アップロードURLの生成
- セキュアなファイルアクセス

### リアルタイム機能
- WebSocketによる自動更新
- タイピングインジケーター
- プレゼンス機能

### スケジューリング
- Cron Jobs
- 遅延実行
- 指定時刻実行

## 🚀 次のステップ

中級をマスターしたら、上級ハンズオンに進みましょう：

→ **次のドキュメント**: `08_hands_on_advanced.md`
