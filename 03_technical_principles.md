# Convex: 技術的原理と公式仕様

## 🏗️ アーキテクチャ全体像

### システム構成

```
┌─────────────────────────────────────────────────────────┐
│                     クライアント層                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
│  │  React   │  │   Vue    │  │  Swift   │  etc...     │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘             │
│       │             │             │                     │
│       └─────────────┴─────────────┘                     │
│                     │                                   │
│              Convex Client SDK                          │
│                     │                                   │
└─────────────────────┼───────────────────────────────────┘
                      │ WebSocket (リアルタイム)
                      │ HTTPS (初期ロード)
┌─────────────────────┼───────────────────────────────────┐
│                     ▼                                   │
│            ┌─────────────────┐                          │
│            │  Convex Backend │                          │
│            │  (Rust + TS)    │                          │
│            └────────┬────────┘                          │
│                     │                                   │
│     ┌───────────────┼───────────────┐                   │
│     │               │               │                   │
│     ▼               ▼               ▼                   │
│ ┌────────┐    ┌─────────┐    ┌──────────┐             │
│ │ Query  │    │Mutation │    │ Action   │             │
│ │Runtime │    │Runtime  │    │ Runtime  │             │
│ └───┬────┘    └────┬────┘    └────┬─────┘             │
│     │              │              │                     │
│     └──────────────┴──────────────┘                     │
│                    │                                    │
│                    ▼                                    │
│         ┌────────────────────┐                          │
│         │  Transaction Layer │                          │
│         │  (ACID保証)        │                          │
│         └──────────┬─────────┘                          │
│                    │                                    │
│                    ▼                                    │
│         ┌────────────────────┐                          │
│         │   Storage Engine   │                          │
│         │   (分散DB)         │                          │
│         └────────────────────┘                          │
└─────────────────────────────────────────────────────────┘
```

## 🔧 コアコンポーネント

### 1. Convex Backend（Rust実装 - 51%）

#### 責務
- HTTPサーバーとWebSocketサーバー
- トランザクション管理
- クエリの依存関係追跡
- リアルタイム更新のプッシュ
- ストレージエンジン

#### 主要な実装部分（`crates/`）
```
crates/
├── local_backend/      # アプリケーションサーバー
├── database/           # ストレージエンジン
├── transaction/        # トランザクション処理
├── isolate/            # JavaScript実行環境
└── common/             # 共通ユーティリティ
```

### 2. UDF Runtime（TypeScript実装 - 39.9%）

#### User-Defined Functions の実行環境

**npm-packages/**
```
npm-packages/
├── udf-runtime/        # クエリ・ミューテーション実行環境
├── udf-tests/          # イソレートテスト
├── system-udfs/        # システム関数（CLI用）
├── convex/             # クライアントSDK
└── server/             # サーバーサイドヘルパー
```

#### 実行フロー
```typescript
// 1. ユーザー定義関数
export const myQuery = query({
  handler: async (ctx) => {
    return await ctx.db.query("users").collect();
  }
});

// 2. UDF Runtimeで実行
// - V8 Isolate内で実行
// - サンドボックス化（セキュリティ）
// - 依存関係の自動追跡
```

## 🔐 トランザクション処理

### ACID特性の実装

#### Atomicity（原子性）
```typescript
// この関数全体が1つのトランザクション
export const transfer = mutation({
  args: { from: v.id("accounts"), to: v.id("accounts"), amount: v.number() },
  handler: async (ctx, args) => {
    const fromAccount = await ctx.db.get(args.from);
    const toAccount = await ctx.db.get(args.to);

    // 両方の更新が成功するか、両方失敗する
    await ctx.db.patch(args.from, {
      balance: fromAccount.balance - args.amount
    });
    await ctx.db.patch(args.to, {
      balance: toAccount.balance + args.amount
    });
  }
});
```

**特徴**:
- begin/commitステートメント不要
- 関数全体が自動的にトランザクション
- エラー時は自動ロールバック

#### Consistency（一貫性）
```typescript
// スキーマバリデーション
export default defineSchema({
  accounts: defineTable({
    balance: v.number(),
    owner: v.id("users"),
  }).index("by_owner", ["owner"]),
});
```

- スキーマによる型制約
- インデックスの整合性
- 外部キー的な関係性の保証

#### Isolation（分離性）

**実装**: Optimistic Concurrency Control (OCC)

```
トランザクション1: Read(X) → Write(X)
                             ↓
トランザクション2:     Read(X) → Write(X)
                                  ↓
                              コンフリクト検出
                                  ↓
                              自動リトライ
```

**特徴**:
- シリアライザブル分離レベル
- 自動的なコンフリクト検出
- 透明な自動リトライ

#### Durability（永続性）
- ディスクへの永続化
- レプリケーション
- バックアップ

### トランザクションの自動リトライ

```typescript
// 開発者が書くコード（リトライロジック不要）
export const incrementCounter = mutation({
  handler: async (ctx) => {
    const counter = await ctx.db.query("counters").first();
    await ctx.db.patch(counter._id, {
      count: counter.count + 1
    });
  }
});

// Convexが内部で行うこと:
// 1. トランザクション開始
// 2. 関数実行
// 3. コンフリクト検出
// 4. コンフリクトがあればリトライ（最大N回）
// 5. コミットまたはアボート
```

## 🔄 リアクティビティの仕組み

### 依存関係追跡（Reactivity Engine）

#### 1. クエリ実行と依存記録
```typescript
export const getUser = query({
  args: { userId: v.id("users") },
  handler: async (ctx, args) => {
    const user = await ctx.db.get(args.userId);
    const posts = await ctx.db
      .query("posts")
      .withIndex("by_author", (q) => q.eq("authorId", args.userId))
      .collect();

    return { user, posts };
  }
});

// Convexが記録する依存関係:
// - users テーブルの特定ドキュメント (args.userId)
// - posts テーブルの by_author インデックス (authorId = args.userId)
```

#### 2. 依存関係グラフ
```
クエリID: query_123
  ├─ users[user_abc]
  └─ posts.by_author[authorId=user_abc]
       ├─ posts[post_1]
       ├─ posts[post_2]
       └─ posts[post_3]
```

#### 3. 変更検出と無効化
```typescript
// ユーザーが新しい投稿を作成
export const createPost = mutation({
  handler: async (ctx, args) => {
    await ctx.db.insert("posts", {
      authorId: args.authorId,
      content: args.content,
    });
  }
});

// Convexの内部処理:
// 1. posts テーブルに変更を検知
// 2. 影響を受けるインデックスを特定 (by_author)
// 3. そのインデックスに依存するクエリを特定 (query_123)
// 4. クエリを再実行
// 5. WebSocket経由でクライアントに新しい結果をプッシュ
```

### WebSocket接続管理

#### クライアント側
```typescript
import { ConvexReactClient } from "convex/react";

const convex = new ConvexReactClient(process.env.NEXT_PUBLIC_CONVEX_URL);

// Reactコンポーネント内
function UserProfile({ userId }) {
  // useQueryが内部でWebSocket接続を管理
  const user = useQuery(api.users.getUser, { userId });

  // データが自動的に最新状態に保たれる
  return <div>{user?.name}</div>;
}
```

#### サーバー側の処理フロー
```
1. クライアント接続
   ↓
2. クエリサブスクリプション登録
   ↓
3. 初回クエリ実行 → 依存関係記録
   ↓
4. 結果をクライアントに送信
   ↓
5. データ変更監視
   ↓
6. 変更検出時:
   - クエリ再実行
   - 差分計算
   - プッシュ通知
```

## 🗄️ ストレージエンジン

### データモデル

#### ドキュメント指向
```typescript
// ドキュメントの例
{
  _id: "user_abc123",
  _creationTime: 1234567890,
  name: "John Doe",
  email: "john@example.com",
  profile: {
    bio: "Software engineer",
    avatar: "https://...",
  },
  tags: ["developer", "typescript"],
}
```

**特徴**:
- 柔軟なスキーマ
- ネストされたオブジェクト
- 配列サポート
- 自動生成フィールド（`_id`, `_creationTime`）

### インデックス

#### 宣言的インデックス定義
```typescript
export default defineSchema({
  messages: defineTable({
    channelId: v.id("channels"),
    authorId: v.id("users"),
    content: v.string(),
    timestamp: v.number(),
  })
    .index("by_channel", ["channelId", "timestamp"])
    .index("by_author", ["authorId"])
    .searchIndex("search_content", {
      searchField: "content",
      filterFields: ["channelId"],
    }),
});
```

#### インデックスの種類

**1. 通常インデックス（B-Tree）**
```typescript
// 範囲クエリ
await ctx.db
  .query("messages")
  .withIndex("by_channel", (q) =>
    q.eq("channelId", channelId)
     .gt("timestamp", startTime)
     .lt("timestamp", endTime)
  )
  .collect();
```

**2. 検索インデックス（全文検索）**
```typescript
// テキスト検索
await ctx.db
  .query("messages")
  .withSearchIndex("search_content", (q) =>
    q.search("content", searchTerm)
     .eq("channelId", channelId)
  )
  .collect();
```

### クエリ最適化

#### クエリプランナー
```typescript
// 非効率なクエリ（警告が出る）
const allUsers = await ctx.db.query("users").collect();
const filtered = allUsers.filter(u => u.email === email);

// 最適化されたクエリ
const user = await ctx.db
  .query("users")
  .withIndex("by_email", (q) => q.eq("email", email))
  .first();
```

**Convexの最適化機能**:
- インデックス使用の推奨
- 開発時のパフォーマンス警告
- 自動的なクエリプラン分析

## 🔒 セキュリティモデル

### サンドボックス実行環境

#### V8 Isolate
```
┌──────────────────────────────────┐
│     V8 Isolate (サンドボックス)    │
│                                  │
│  ┌────────────────────────────┐  │
│  │  User-Defined Function     │  │
│  │  - 制限されたAPI           │  │
│  │  - メモリ制限             │  │
│  │  - CPU時間制限            │  │
│  └────────────────────────────┘  │
│                                  │
│  許可される操作:                  │
│  - ctx.db.* (データベース操作)    │
│  - ctx.auth.* (認証情報)         │
│  - ctx.storage.* (ファイル操作)   │
│                                  │
│  禁止される操作:                  │
│  - ファイルシステムアクセス        │
│  - ネットワーク（Actions除く）     │
│  - プロセス操作                  │
└──────────────────────────────────┘
```

### 認証・認可

#### 行レベルセキュリティ
```typescript
// 認証されたユーザーのみデータ取得可能
export const getMyProfile = query({
  handler: async (ctx) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Unauthenticated");
    }

    return await ctx.db
      .query("users")
      .withIndex("by_token", (q) =>
        q.eq("tokenIdentifier", identity.tokenIdentifier)
      )
      .unique();
  }
});

// 自分のデータのみ更新可能
export const updateProfile = mutation({
  args: { name: v.string() },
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

    await ctx.db.patch(user._id, { name: args.name });
  }
});
```

## 🌐 分散システムとしての設計

### コンセンサスプロトコル

Convexは、James CowlingのPhD研究をベースにした独自のコンセンサスプロトコルを実装しています。

#### Raft風のコンセンサス
```
┌──────────┐     ┌──────────┐     ┌──────────┐
│  Node 1  │     │  Node 2  │     │  Node 3  │
│ (Leader) │────▶│(Follower)│     │(Follower)│
└──────────┘     └──────────┘     └──────────┘
     │                 │                 │
     └─────────────────┴─────────────────┘
              Replication Log
```

**特徴**:
- リーダー選出
- ログレプリケーション
- 障害検出と復旧
- クォーラムベースのコミット

### レプリケーションとフェイルオーバー

```typescript
// 開発者の視点（透明）
export const createUser = mutation({
  handler: async (ctx, args) => {
    // この書き込みは自動的にレプリケートされる
    await ctx.db.insert("users", args);
  }
});

// Convex内部の処理:
// 1. Leaderノードで書き込み
// 2. Followerノードにレプリケート
// 3. クォーラム（過半数）の確認
// 4. クライアントに成功を返す
// 5. 残りのノードに非同期レプリケート
```

## ⚡ パフォーマンス最適化

### クエリキャッシング

```typescript
// 同じクエリの結果は自動的にキャッシュ
const user1 = useQuery(api.users.get, { id: "user_123" });
const user2 = useQuery(api.users.get, { id: "user_123" });
// ネットワークリクエストは1回のみ

// データ変更時は自動的に無効化
```

### バッチ処理

```typescript
// 複数の読み込みは自動的にバッチ化
export const getDashboard = query({
  handler: async (ctx) => {
    // これらは並列実行される
    const [user, posts, comments] = await Promise.all([
      ctx.db.query("users").first(),
      ctx.db.query("posts").collect(),
      ctx.db.query("comments").collect(),
    ]);

    return { user, posts, comments };
  }
});
```

### コネクションプーリング
- WebSocket接続の再利用
- データベース接続プール
- 効率的なリソース管理

## 📊 スケーラビリティ

### 水平スケーリング

```
           Load Balancer
                │
        ┌───────┼───────┐
        ▼       ▼       ▼
    ┌──────┐ ┌──────┐ ┌──────┐
    │Node 1│ │Node 2│ │Node 3│
    └───┬──┘ └───┬──┘ └───┬──┘
        │        │        │
        └────────┴────────┘
              │
        ┌─────▼──────┐
        │ Distributed│
        │  Storage   │
        └────────────┘
```

**特徴**:
- ステートレスなアプリケーション層
- スケールアウト可能なストレージ
- 自動負荷分散

### 垂直スケーリング

- CPU/メモリの動的割り当て
- ホットパーティションの検出
- 自動リソース調整

## 🔧 開発者ツール

### ローカル開発環境

```bash
# ローカルバックエンドの起動
npx convex dev

# 自動的に提供される機能:
# - ホットリロード
# - ダッシュボード (localhost:3210)
# - ログストリーミング
# - デバッグツール
```

### ダッシュボード機能

1. **データブラウザ**: リアルタイムでデータ確認
2. **ログビューア**: 関数実行ログ
3. **関数テスター**: GUIからの関数実行
4. **スキーマビジュアライザ**: テーブル構造の可視化

## 💭 学習のポイント

このセクションを学習した後、以下を理解しているか確認してください：

- [ ] Convexのアーキテクチャ全体像
- [ ] トランザクションのACID特性の実装
- [ ] リアクティビティの仕組み（依存関係追跡）
- [ ] WebSocket経由のリアルタイム更新
- [ ] ストレージエンジンとインデックス
- [ ] セキュリティモデル（サンドボックス、認証）
- [ ] 分散システムとしての設計（コンセンサス、レプリケーション）
- [ ] パフォーマンス最適化の仕組み

## 📚 次のステップ

技術的原理を理解したら、次は具体的な機能一覧を学びましょう：

→ **次のドキュメント**: `04_features_overview.md`
