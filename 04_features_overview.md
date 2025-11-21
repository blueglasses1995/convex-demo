# Convex: 機能一覧と公式仕様

## 📋 機能カテゴリ

Convexの機能は以下のカテゴリに分類されます：

1. **データベース機能**
2. **関数実行環境**
3. **認証・認可**
4. **ファイルストレージ**
5. **スケジューリング**
6. **検索機能**
7. **開発者ツール**
8. **デプロイメント**
9. **統合・エコシステム**

## 1️⃣ データベース機能

### 1.1 スキーマ定義

```typescript
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  users: defineTable({
    name: v.string(),
    email: v.string(),
    age: v.optional(v.number()),
    profile: v.object({
      bio: v.string(),
      avatar: v.optional(v.string()),
    }),
    tags: v.array(v.string()),
  }),
});
```

**特徴**:
- TypeScriptベースの型定義
- ネストされたオブジェクト
- 配列サポート
- オプショナルフィールド
- バリデーション自動実行

### 1.2 サポートされるデータ型

| 型 | 説明 | 例 |
|---|------|---|
| `v.string()` | 文字列 | `"Hello"` |
| `v.number()` | 数値 | `42`, `3.14` |
| `v.boolean()` | 真偽値 | `true`, `false` |
| `v.null()` | null | `null` |
| `v.id("table")` | ドキュメントID | `"user_abc123"` |
| `v.array(type)` | 配列 | `[1, 2, 3]` |
| `v.object({...})` | オブジェクト | `{foo: "bar"}` |
| `v.union(...)` | ユニオン型 | `v.union(v.string(), v.number())` |
| `v.optional(type)` | オプショナル | `undefined` or 値 |
| `v.any()` | 任意の型 | 任意 |
| `v.bytes()` | バイナリデータ | `ArrayBuffer` |

### 1.3 インデックス

#### 通常インデックス
```typescript
export default defineSchema({
  messages: defineTable({
    channelId: v.id("channels"),
    authorId: v.id("users"),
    content: v.string(),
    timestamp: v.number(),
  })
    // 単一フィールドインデックス
    .index("by_author", ["authorId"])
    // 複合インデックス（ソート順も定義）
    .index("by_channel_time", ["channelId", "timestamp"]),
});
```

**用途**:
- 高速な検索
- 範囲クエリ
- ソート

#### 検索インデックス（全文検索）
```typescript
export default defineSchema({
  documents: defineTable({
    title: v.string(),
    content: v.string(),
    categoryId: v.id("categories"),
  })
    .searchIndex("search_docs", {
      searchField: "content",
      filterFields: ["categoryId"],
    }),
});
```

**用途**:
- テキスト検索
- フィルタリング付き検索

### 1.4 CRUD操作

#### Create（作成）
```typescript
await ctx.db.insert("users", {
  name: "Alice",
  email: "alice@example.com",
});
```

#### Read（読み取り）
```typescript
// ID指定
const user = await ctx.db.get(userId);

// クエリ
const users = await ctx.db.query("users").collect();

// インデックス使用
const user = await ctx.db
  .query("users")
  .withIndex("by_email", (q) => q.eq("email", email))
  .unique();

// 範囲クエリ
const recentMessages = await ctx.db
  .query("messages")
  .withIndex("by_channel_time", (q) =>
    q.eq("channelId", channelId)
     .gt("timestamp", Date.now() - 3600000)
  )
  .collect();
```

#### Update（更新）
```typescript
// 部分更新
await ctx.db.patch(userId, {
  name: "Alice Smith",
});

// 完全置換
await ctx.db.replace(userId, {
  name: "Alice Smith",
  email: "alice@example.com",
  // すべてのフィールドが必要
});
```

#### Delete（削除）
```typescript
await ctx.db.delete(userId);
```

### 1.5 リレーション

```typescript
// ユーザーの投稿を取得
export const getUserWithPosts = query({
  args: { userId: v.id("users") },
  handler: async (ctx, args) => {
    const user = await ctx.db.get(args.userId);

    const posts = await ctx.db
      .query("posts")
      .withIndex("by_author", (q) => q.eq("authorId", args.userId))
      .collect();

    return { ...user, posts };
  },
});
```

**パターン**:
- One-to-Many: インデックス + クエリ
- Many-to-Many: 中間テーブル
- Nested Objects: 埋め込みドキュメント

## 2️⃣ 関数実行環境

### 2.1 Query（クエリ）

**特徴**:
- 読み取り専用
- リアクティブ（自動更新）
- キャッシュ可能
- 高速

```typescript
export const listTasks = query({
  args: {},
  handler: async (ctx) => {
    return await ctx.db.query("tasks").collect();
  },
});
```

**制約**:
- データベース書き込み不可
- 外部APIコール不可
- 副作用なし（Pure Function）

### 2.2 Mutation（ミューテーション）

**特徴**:
- 読み取り + 書き込み
- トランザクション保証
- 自動リトライ

```typescript
export const createTask = mutation({
  args: {
    text: v.string(),
    priority: v.union(v.literal("low"), v.literal("high")),
  },
  handler: async (ctx, args) => {
    const taskId = await ctx.db.insert("tasks", {
      text: args.text,
      priority: args.priority,
      completed: false,
      createdAt: Date.now(),
    });

    return taskId;
  },
});
```

**制約**:
- 外部APIコール不可
- 決定的（Deterministic）であるべき

### 2.3 Action（アクション）

**特徴**:
- 外部APIコール可能
- 非決定的処理可能
- Query/Mutationを呼び出し可能

```typescript
export const sendEmail = action({
  args: {
    to: v.string(),
    subject: v.string(),
    body: v.string(),
  },
  handler: async (ctx, args) => {
    // 外部API呼び出し
    await fetch("https://api.sendgrid.com/v3/mail/send", {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${process.env.SENDGRID_API_KEY}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        personalizations: [{ to: [{ email: args.to }] }],
        from: { email: "noreply@example.com" },
        subject: args.subject,
        content: [{ type: "text/plain", value: args.body }],
      }),
    });

    // Mutationを呼び出してログ保存
    await ctx.runMutation(api.emails.logSent, {
      to: args.to,
      sentAt: Date.now(),
    });
  },
});
```

**用途**:
- 外部サービス連携
- 決定的でない処理（ランダム、タイムスタンプ）
- 長時間実行

### 2.4 HTTP Action

```typescript
import { httpRouter } from "convex/server";
import { httpAction } from "./_generated/server";

const http = httpRouter();

http.route({
  path: "/webhook",
  method: "POST",
  handler: httpAction(async (ctx, request) => {
    const payload = await request.json();

    await ctx.runMutation(api.webhooks.process, payload);

    return new Response(JSON.stringify({ success: true }), {
      status: 200,
      headers: { "Content-Type": "application/json" },
    });
  }),
});

export default http;
```

**用途**:
- Webhook受信
- カスタムAPIエンドポイント
- サードパーティ統合

## 3️⃣ 認証・認可

### 3.1 認証プロバイダー統合

サポートされるプロバイダー:
- **Clerk**: 推奨（公式統合）
- **Auth0**
- **Firebase Auth**
- **Custom JWT**: 独自認証システム

#### Clerk統合例
```typescript
// convex/users.ts
import { v } from "convex/values";
import { mutation, query } from "./_generated/server";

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

export const store = mutation({
  args: {},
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
      return existing._id;
    }

    const userId = await ctx.db.insert("users", {
      tokenIdentifier: identity.tokenIdentifier,
      name: identity.name ?? "Anonymous",
      email: identity.email,
    });

    return userId;
  },
});
```

### 3.2 行レベルセキュリティ

```typescript
// 自分のデータのみアクセス可能
export const getMyTasks = query({
  handler: async (ctx) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Unauthenticated");
    }

    const user = await getUserByIdentity(ctx, identity);

    return await ctx.db
      .query("tasks")
      .withIndex("by_owner", (q) => q.eq("ownerId", user._id))
      .collect();
  },
});
```

### 3.3 役割ベースアクセス制御（RBAC）

```typescript
// convex/schema.ts
export default defineSchema({
  users: defineTable({
    name: v.string(),
    email: v.string(),
    role: v.union(
      v.literal("admin"),
      v.literal("editor"),
      v.literal("viewer")
    ),
  }),
});

// convex/admin.ts
export const deleteUser = mutation({
  args: { userId: v.id("users") },
  handler: async (ctx, args) => {
    const currentUser = await getCurrentUser(ctx);

    if (currentUser.role !== "admin") {
      throw new Error("Unauthorized: Admin access required");
    }

    await ctx.db.delete(args.userId);
  },
});
```

## 4️⃣ ファイルストレージ

### 4.1 ファイルアップロード

```typescript
// クライアント側
import { useMutation } from "convex/react";
import { api } from "../convex/_generated/api";

function FileUpload() {
  const generateUploadUrl = useMutation(api.files.generateUploadUrl);
  const saveFile = useMutation(api.files.saveFile);

  const handleUpload = async (file: File) => {
    // 1. アップロードURL生成
    const uploadUrl = await generateUploadUrl();

    // 2. ファイルアップロード
    const result = await fetch(uploadUrl, {
      method: "POST",
      headers: { "Content-Type": file.type },
      body: file,
    });

    const { storageId } = await result.json();

    // 3. メタデータ保存
    await saveFile({ storageId, name: file.name, type: file.type });
  };

  return <input type="file" onChange={(e) => handleUpload(e.target.files[0])} />;
}
```

```typescript
// convex/files.ts
export const generateUploadUrl = mutation({
  handler: async (ctx) => {
    return await ctx.storage.generateUploadUrl();
  },
});

export const saveFile = mutation({
  args: {
    storageId: v.string(),
    name: v.string(),
    type: v.string(),
  },
  handler: async (ctx, args) => {
    await ctx.db.insert("files", {
      storageId: args.storageId,
      name: args.name,
      type: args.type,
      uploadedAt: Date.now(),
    });
  },
});
```

### 4.2 ファイル取得

```typescript
export const getFileUrl = query({
  args: { storageId: v.string() },
  handler: async (ctx, args) => {
    return await ctx.storage.getUrl(args.storageId);
  },
});
```

### 4.3 ファイル削除

```typescript
export const deleteFile = mutation({
  args: { fileId: v.id("files") },
  handler: async (ctx, args) => {
    const file = await ctx.db.get(args.fileId);
    if (!file) {
      throw new Error("File not found");
    }

    await ctx.storage.delete(file.storageId);
    await ctx.db.delete(args.fileId);
  },
});
```

## 5️⃣ スケジューリング

### 5.1 Cron Jobs

```typescript
// convex/crons.ts
import { cronJobs } from "convex/server";
import { internal } from "./_generated/api";

const crons = cronJobs();

// 毎日午前2時に実行
crons.daily(
  "daily cleanup",
  { hourUTC: 2, minuteUTC: 0 },
  internal.cleanup.deleteOldData
);

// 5分ごとに実行
crons.interval(
  "refresh cache",
  { minutes: 5 },
  internal.cache.refresh
);

// Cron式で指定
crons.cron(
  "complex schedule",
  "0 */2 * * 1-5", // 平日の2時間ごと
  internal.tasks.process
);

export default crons;
```

### 5.2 遅延実行

```typescript
export const scheduleReminder = mutation({
  args: {
    taskId: v.id("tasks"),
    delayMs: v.number(),
  },
  handler: async (ctx, args) => {
    await ctx.scheduler.runAfter(
      args.delayMs,
      internal.notifications.sendReminder,
      { taskId: args.taskId }
    );
  },
});
```

### 5.3 指定時刻実行

```typescript
export const scheduleAt = mutation({
  args: {
    taskId: v.id("tasks"),
    scheduledTime: v.number(), // Unix timestamp
  },
  handler: async (ctx, args) => {
    await ctx.scheduler.runAt(
      args.scheduledTime,
      internal.tasks.execute,
      { taskId: args.taskId }
    );
  },
});
```

## 6️⃣ 検索機能

### 6.1 全文検索

```typescript
// スキーマ定義
export default defineSchema({
  articles: defineTable({
    title: v.string(),
    content: v.string(),
    categoryId: v.id("categories"),
    published: v.boolean(),
  })
    .searchIndex("search_articles", {
      searchField: "content",
      filterFields: ["categoryId", "published"],
    }),
});

// 検索クエリ
export const searchArticles = query({
  args: {
    searchTerm: v.string(),
    categoryId: v.optional(v.id("categories")),
  },
  handler: async (ctx, args) => {
    let query = ctx.db
      .query("articles")
      .withSearchIndex("search_articles", (q) =>
        q.search("content", args.searchTerm)
      );

    if (args.categoryId) {
      query = query.filter((q) =>
        q.eq(q.field("categoryId"), args.categoryId)
      );
    }

    return await query.collect();
  },
});
```

### 6.2 ベクトル検索（Vector Search）

```typescript
// ベクトルインデックス定義
export default defineSchema({
  embeddings: defineTable({
    text: v.string(),
    embedding: v.array(v.number()), // 埋め込みベクトル
    metadata: v.object({
      source: v.string(),
      timestamp: v.number(),
    }),
  })
    .vectorIndex("by_embedding", {
      vectorField: "embedding",
      dimensions: 1536, // OpenAI ada-002
      filterFields: ["metadata.source"],
    }),
});

// 類似検索
export const similaritySearch = query({
  args: {
    queryEmbedding: v.array(v.number()),
    limit: v.number(),
  },
  handler: async (ctx, args) => {
    const results = await ctx.db
      .query("embeddings")
      .withVectorIndex("by_embedding", (q) =>
        q.similar("embedding", args.queryEmbedding, args.limit)
      )
      .collect();

    return results;
  },
});
```

## 7️⃣ 開発者ツール

### 7.1 ローカル開発

```bash
# 開発サーバー起動
npx convex dev

# 機能:
# - ホットリロード
# - ダッシュボード (http://localhost:3210)
# - ログストリーミング
# - 型生成
```

### 7.2 ダッシュボード

**機能**:
- データブラウザ（CRUD操作）
- 関数テスター
- ログビューア
- パフォーマンスモニタリング
- スキーマビジュアライザ

### 7.3 CLI

```bash
# プロジェクト初期化
npx convex init

# 開発環境
npx convex dev

# デプロイ
npx convex deploy

# データエクスポート
npx convex export

# データインポート
npx convex import

# 環境変数設定
npx convex env set API_KEY "secret-value"
```

### 7.4 型生成

```typescript
// 自動生成される型定義
import { api } from "../convex/_generated/api";
import { Id } from "../convex/_generated/dataModel";

// 型安全な関数呼び出し
const task = await ctx.db.get(taskId); // task の型が自動推論
```

## 8️⃣ デプロイメント

### 8.1 Convex Cloud

```bash
# プロダクションデプロイ
npx convex deploy --prod

# ステージング環境
npx convex deploy --staging
```

**特徴**:
- 自動スケーリング
- グローバルCDN
- 自動バックアップ
- 99.9% SLA

### 8.2 セルフホスト

```yaml
# docker-compose.yml
version: '3.8'
services:
  convex:
    image: convex/backend:latest
    ports:
      - "3210:3210"
    environment:
      - DATABASE_URL=postgres://...
      - CONVEX_SITE_URL=https://myapp.com
    volumes:
      - ./convex:/app/convex
```

**要件**:
- PostgreSQL 14+
- Docker / Kubernetes
- 2GB+ RAM

### 8.3 環境変数

```typescript
// convex/config.ts
export const config = {
  apiKey: process.env.API_KEY!,
  environment: process.env.CONVEX_CLOUD_URL?.includes("prod")
    ? "production"
    : "development",
};

// 使用例
export const callExternalAPI = action({
  handler: async (ctx) => {
    const response = await fetch("https://api.example.com", {
      headers: {
        "Authorization": `Bearer ${process.env.API_KEY}`,
      },
    });
    return await response.json();
  },
});
```

## 9️⃣ 統合・エコシステム

### 9.1 フロントエンドフレームワーク

#### React
```typescript
import { ConvexReactClient } from "convex/react";
import { ConvexProvider, useQuery, useMutation } from "convex/react";

const convex = new ConvexReactClient(process.env.NEXT_PUBLIC_CONVEX_URL);

function App() {
  return (
    <ConvexProvider client={convex}>
      <TaskList />
    </ConvexProvider>
  );
}

function TaskList() {
  const tasks = useQuery(api.tasks.list);
  const addTask = useMutation(api.tasks.add);

  return (
    <div>
      {tasks?.map(task => <div key={task._id}>{task.text}</div>)}
      <button onClick={() => addTask({ text: "New task" })}>Add</button>
    </div>
  );
}
```

#### Next.js
- App Router サポート
- Server Components サポート
- ISR / SSG 統合

#### Vue / Nuxt
```typescript
import { createConvexVue } from "@convex-vue/core";

const convexVue = createConvexVue({
  convexUrl: import.meta.env.VITE_CONVEX_URL,
});

app.use(convexVue);
```

### 9.2 認証統合

- **Clerk**: 公式統合（推奨）
- **Auth0**: JWT統合
- **NextAuth.js**: カスタムJWT
- **Firebase Auth**: カスタムJWT

### 9.3 その他の統合

| サービス | 用途 | 統合方法 |
|---------|------|----------|
| Stripe | 決済 | Actions |
| SendGrid | メール送信 | Actions |
| Twilio | SMS送信 | Actions |
| OpenAI | AI機能 | Actions |
| Replicate | AI画像生成 | Actions |
| Vercel | ホスティング | ネイティブ統合 |
| Netlify | ホスティング | 環境変数設定 |

## 📊 制約と制限

### クォータ（Free Tier）

| リソース | 制限 |
|---------|------|
| データベースサイズ | 1 GB |
| ファイルストレージ | 1 GB |
| 関数実行時間 | 10秒/実行 |
| 同時接続 | 100 |
| 帯域幅 | 10 GB/月 |

### 技術的制限

| 項目 | 制限 |
|------|------|
| ドキュメントサイズ | 1 MB |
| クエリ結果サイズ | 8 MB |
| インデックス数/テーブル | 32 |
| 検索インデックス数/テーブル | 4 |
| ネスト深度 | 16 レベル |

## 💭 学習のポイント

このセクションを学習した後、以下を理解しているか確認してください：

- [ ] すべての主要機能カテゴリを把握している
- [ ] Query/Mutation/Actionの違いと使い分け
- [ ] スキーマ定義とバリデーション
- [ ] 認証・認可の実装方法
- [ ] ファイルストレージの使い方
- [ ] スケジューリング機能
- [ ] 検索機能（全文検索・ベクトル検索）
- [ ] 開発ツールとCLI
- [ ] デプロイメントオプション

## 📚 次のステップ

機能一覧を理解したら、次は各機能の詳細を深く学びましょう：

→ **次のドキュメント**: `05_features_detailed.md`
