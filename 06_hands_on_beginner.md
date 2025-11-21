# Convex: 初級ハンズオン

このハンズオンでは、Convexの基礎を実際に手を動かしながら学びます。

## 🎯 学習目標

- Convexプロジェクトのセットアップができる
- 基本的なCRUD操作を実装できる
- リアルタイム更新を体験する
- クライアントとの統合を理解する

## 📋 前提条件

- Node.js 18+ インストール済み
- npm または pnpm
- エディタ（VS Code推奨）
- Convexアカウント（https://convex.dev - 無料）

## プロジェクト1: セットアップとHello World

### 所要時間: 30分

### ステップ1: プロジェクト作成

```bash
# Next.js + Convexプロジェクト作成
npx create-next-app@latest convex-hello --typescript --tailwind --app
cd convex-hello

# Convexインストール
npm install convex

# Convex初期化
npx convex dev
```

初回実行時にブラウザが開き、Convexアカウントへのログインが求められます。

### ステップ2: スキーマ定義

```typescript
// convex/schema.ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  messages: defineTable({
    text: v.string(),
    author: v.string(),
  }),
});
```

### ステップ3: 関数定義

```typescript
// convex/messages.ts
import { query, mutation } from "./_generated/server";
import { v } from "convex/values";

// メッセージ一覧取得
export const list = query({
  handler: async (ctx) => {
    return await ctx.db.query("messages").order("desc").collect();
  },
});

// メッセージ送信
export const send = mutation({
  args: {
    text: v.string(),
    author: v.string(),
  },
  handler: async (ctx, args) => {
    await ctx.db.insert("messages", {
      text: args.text,
      author: args.author,
    });
  },
});
```

### ステップ4: Reactコンポーネント

```typescript
// app/providers.tsx
"use client";

import { ConvexProvider, ConvexReactClient } from "convex/react";
import { ReactNode } from "react";

const convex = new ConvexReactClient(process.env.NEXT_PUBLIC_CONVEX_URL!);

export function ConvexClientProvider({ children }: { children: ReactNode }) {
  return <ConvexProvider client={convex}>{children}</ConvexProvider>;
}
```

```typescript
// app/layout.tsx
import { ConvexClientProvider } from "./providers";
import "./globals.css";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="ja">
      <body>
        <ConvexClientProvider>{children}</ConvexClientProvider>
      </body>
    </html>
  );
}
```

```typescript
// app/page.tsx
"use client";

import { useQuery, useMutation } from "convex/react";
import { api } from "../convex/_generated/api";
import { FormEvent, useState } from "react";

export default function Home() {
  const messages = useQuery(api.messages.list);
  const sendMessage = useMutation(api.messages.send);
  const [author, setAuthor] = useState("");
  const [text, setText] = useState("");

  const handleSubmit = (e: FormEvent) => {
    e.preventDefault();
    sendMessage({ author, text });
    setText("");
  };

  return (
    <main className="max-w-2xl mx-auto p-8">
      <h1 className="text-3xl font-bold mb-8">Convex Hello World</h1>

      <form onSubmit={handleSubmit} className="mb-8 space-y-4">
        <input
          type="text"
          placeholder="Your name"
          value={author}
          onChange={(e) => setAuthor(e.target.value)}
          className="w-full p-2 border rounded"
          required
        />
        <input
          type="text"
          placeholder="Your message"
          value={text}
          onChange={(e) => setText(e.target.value)}
          className="w-full p-2 border rounded"
          required
        />
        <button
          type="submit"
          className="w-full bg-blue-500 text-white p-2 rounded hover:bg-blue-600"
        >
          Send Message
        </button>
      </form>

      <div className="space-y-4">
        {messages?.map((message) => (
          <div key={message._id} className="border p-4 rounded">
            <p className="font-bold">{message.author}</p>
            <p>{message.text}</p>
          </div>
        ))}
      </div>
    </main>
  );
}
```

### ステップ5: 環境変数設定

```bash
# .env.local
NEXT_PUBLIC_CONVEX_URL="your-convex-url-here"
```

`npx convex dev` 実行時に表示されるURLを設定します。

### ステップ6: 実行

```bash
# ターミナル1: Convex開発サーバー
npx convex dev

# ターミナル2: Next.js開発サーバー
npm run dev
```

ブラウザで `http://localhost:3000` を開き、メッセージを送信してみましょう。

### 🎉 達成したこと

- [x] Convexプロジェクトのセットアップ
- [x] スキーマ定義
- [x] Query/Mutationの実装
- [x] Reactとの統合
- [x] リアルタイム更新の確認

## プロジェクト2: Todoアプリ

### 所要時間: 2-3時間

### 機能要件

- [ ] Todoの作成
- [ ] Todoの一覧表示
- [ ] Todoの完了/未完了切り替え
- [ ] Todoの削除
- [ ] 完了済みTodoのフィルタリング

### ステップ1: スキーマ定義

```typescript
// convex/schema.ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  todos: defineTable({
    text: v.string(),
    isCompleted: v.boolean(),
    createdAt: v.number(),
  }).index("by_creation_time", ["createdAt"]),
});
```

### ステップ2: CRUD関数実装

```typescript
// convex/todos.ts
import { query, mutation } from "./_generated/server";
import { v } from "convex/values";

// Todo一覧取得
export const list = query({
  args: {
    filter: v.optional(v.union(
      v.literal("all"),
      v.literal("active"),
      v.literal("completed")
    )),
  },
  handler: async (ctx, args) => {
    const todos = await ctx.db
      .query("todos")
      .withIndex("by_creation_time")
      .order("desc")
      .collect();

    const filter = args.filter || "all";

    if (filter === "active") {
      return todos.filter(todo => !todo.isCompleted);
    } else if (filter === "completed") {
      return todos.filter(todo => todo.isCompleted);
    }

    return todos;
  },
});

// Todo作成
export const create = mutation({
  args: {
    text: v.string(),
  },
  handler: async (ctx, args) => {
    const todoId = await ctx.db.insert("todos", {
      text: args.text,
      isCompleted: false,
      createdAt: Date.now(),
    });

    return todoId;
  },
});

// 完了状態切り替え
export const toggle = mutation({
  args: {
    id: v.id("todos"),
  },
  handler: async (ctx, args) => {
    const todo = await ctx.db.get(args.id);
    if (!todo) {
      throw new Error("Todo not found");
    }

    await ctx.db.patch(args.id, {
      isCompleted: !todo.isCompleted,
    });
  },
});

// Todo削除
export const remove = mutation({
  args: {
    id: v.id("todos"),
  },
  handler: async (ctx, args) => {
    await ctx.db.delete(args.id);
  },
});

// 完了済みTodoを一括削除
export const clearCompleted = mutation({
  handler: async (ctx) => {
    const completed = await ctx.db
      .query("todos")
      .filter((q) => q.eq(q.field("isCompleted"), true))
      .collect();

    await Promise.all(
      completed.map(todo => ctx.db.delete(todo._id))
    );
  },
});
```

### ステップ3: UIコンポーネント

```typescript
// app/todos/page.tsx
"use client";

import { useQuery, useMutation } from "convex/react";
import { api } from "../../convex/_generated/api";
import { useState } from "react";
import { Id } from "../../convex/_generated/dataModel";

type Filter = "all" | "active" | "completed";

export default function TodosPage() {
  const [text, setText] = useState("");
  const [filter, setFilter] = useState<Filter>("all");

  const todos = useQuery(api.todos.list, { filter });
  const createTodo = useMutation(api.todos.create);
  const toggleTodo = useMutation(api.todos.toggle);
  const removeTodo = useMutation(api.todos.remove);
  const clearCompleted = useMutation(api.todos.clearCompleted);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!text.trim()) return;

    await createTodo({ text });
    setText("");
  };

  const activeCount = todos?.filter(t => !t.isCompleted).length || 0;
  const completedCount = todos?.filter(t => t.isCompleted).length || 0;

  return (
    <div className="max-w-2xl mx-auto p-8">
      <h1 className="text-4xl font-bold mb-8 text-center">Todo App</h1>

      {/* 入力フォーム */}
      <form onSubmit={handleSubmit} className="mb-8">
        <div className="flex gap-2">
          <input
            type="text"
            value={text}
            onChange={(e) => setText(e.target.value)}
            placeholder="What needs to be done?"
            className="flex-1 p-3 border rounded-lg"
          />
          <button
            type="submit"
            className="bg-blue-500 text-white px-6 py-3 rounded-lg hover:bg-blue-600"
          >
            Add
          </button>
        </div>
      </form>

      {/* フィルター */}
      <div className="flex gap-2 mb-4">
        <button
          onClick={() => setFilter("all")}
          className={`px-4 py-2 rounded ${
            filter === "all" ? "bg-blue-500 text-white" : "bg-gray-200"
          }`}
        >
          All ({todos?.length || 0})
        </button>
        <button
          onClick={() => setFilter("active")}
          className={`px-4 py-2 rounded ${
            filter === "active" ? "bg-blue-500 text-white" : "bg-gray-200"
          }`}
        >
          Active ({activeCount})
        </button>
        <button
          onClick={() => setFilter("completed")}
          className={`px-4 py-2 rounded ${
            filter === "completed" ? "bg-blue-500 text-white" : "bg-gray-200"
          }`}
        >
          Completed ({completedCount})
        </button>
      </div>

      {/* Todo一覧 */}
      <div className="space-y-2 mb-4">
        {todos?.map((todo) => (
          <div
            key={todo._id}
            className="flex items-center gap-3 p-3 border rounded-lg hover:bg-gray-50"
          >
            <input
              type="checkbox"
              checked={todo.isCompleted}
              onChange={() => toggleTodo({ id: todo._id })}
              className="w-5 h-5"
            />
            <span
              className={`flex-1 ${
                todo.isCompleted ? "line-through text-gray-500" : ""
              }`}
            >
              {todo.text}
            </span>
            <button
              onClick={() => removeTodo({ id: todo._id })}
              className="text-red-500 hover:text-red-700"
            >
              Delete
            </button>
          </div>
        ))}
      </div>

      {/* アクション */}
      {completedCount > 0 && (
        <button
          onClick={() => clearCompleted()}
          className="text-red-500 hover:text-red-700"
        >
          Clear completed ({completedCount})
        </button>
      )}
    </div>
  );
}
```

### ステップ4: テスト

1. Todoを作成してみましょう
2. チェックボックスをクリックして完了状態を切り替えてみましょう
3. フィルターを切り替えてみましょう
4. 別のブラウザウィンドウを開いて、リアルタイム同期を確認してみましょう

### 🎉 達成したこと

- [x] 複数のMutationの実装
- [x] フィルタリング機能
- [x] 条件付きクエリ
- [x] バッチ削除

## プロジェクト3: リアルタイムカウンター

### 所要時間: 1時間

### 機能要件

- [ ] グローバルカウンターの表示
- [ ] インクリメント/デクリメント
- [ ] 複数クライアント間でのリアルタイム同期
- [ ] カウンター履歴の表示

### ステップ1: スキーマ

```typescript
// convex/schema.ts
export default defineSchema({
  counter: defineTable({
    name: v.string(),
    value: v.number(),
  }).index("by_name", ["name"]),

  counterHistory: defineTable({
    counterName: v.string(),
    previousValue: v.number(),
    newValue: v.number(),
    action: v.union(v.literal("increment"), v.literal("decrement")),
    timestamp: v.number(),
  }).index("by_counter", ["counterName", "timestamp"]),
});
```

### ステップ2: 関数実装

```typescript
// convex/counter.ts
import { query, mutation } from "./_generated/server";
import { v } from "convex/values";

// カウンター取得または初期化
export const get = query({
  args: { name: v.string() },
  handler: async (ctx, args) => {
    let counter = await ctx.db
      .query("counter")
      .withIndex("by_name", (q) => q.eq("name", args.name))
      .unique();

    if (!counter) {
      // 初回アクセス時は0で初期化
      const id = await ctx.db.insert("counter", {
        name: args.name,
        value: 0,
      });
      counter = await ctx.db.get(id);
    }

    return counter;
  },
});

// インクリメント
export const increment = mutation({
  args: { name: v.string() },
  handler: async (ctx, args) => {
    const counter = await ctx.db
      .query("counter")
      .withIndex("by_name", (q) => q.eq("name", args.name))
      .unique();

    if (!counter) {
      const id = await ctx.db.insert("counter", {
        name: args.name,
        value: 1,
      });

      await ctx.db.insert("counterHistory", {
        counterName: args.name,
        previousValue: 0,
        newValue: 1,
        action: "increment",
        timestamp: Date.now(),
      });

      return 1;
    }

    const newValue = counter.value + 1;
    await ctx.db.patch(counter._id, { value: newValue });

    await ctx.db.insert("counterHistory", {
      counterName: args.name,
      previousValue: counter.value,
      newValue,
      action: "increment",
      timestamp: Date.now(),
    });

    return newValue;
  },
});

// デクリメント
export const decrement = mutation({
  args: { name: v.string() },
  handler: async (ctx, args) => {
    const counter = await ctx.db
      .query("counter")
      .withIndex("by_name", (q) => q.eq("name", args.name))
      .unique();

    if (!counter) {
      const id = await ctx.db.insert("counter", {
        name: args.name,
        value: -1,
      });

      await ctx.db.insert("counterHistory", {
        counterName: args.name,
        previousValue: 0,
        newValue: -1,
        action: "decrement",
        timestamp: Date.now(),
      });

      return -1;
    }

    const newValue = counter.value - 1;
    await ctx.db.patch(counter._id, { value: newValue });

    await ctx.db.insert("counterHistory", {
      counterName: args.name,
      previousValue: counter.value,
      newValue,
      action: "decrement",
      timestamp: Date.now(),
    });

    return newValue;
  },
});

// 履歴取得
export const getHistory = query({
  args: { name: v.string(), limit: v.number() },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("counterHistory")
      .withIndex("by_counter", (q) => q.eq("counterName", args.name))
      .order("desc")
      .take(args.limit);
  },
});
```

### ステップ3: UIコンポーネント

```typescript
// app/counter/page.tsx
"use client";

import { useQuery, useMutation } from "convex/react";
import { api } from "../../convex/_generated/api";

export default function CounterPage() {
  const counter = useQuery(api.counter.get, { name: "global" });
  const history = useQuery(api.counter.getHistory, { name: "global", limit: 10 });
  const increment = useMutation(api.counter.increment);
  const decrement = useMutation(api.counter.decrement);

  return (
    <div className="max-w-2xl mx-auto p-8">
      <h1 className="text-4xl font-bold mb-8 text-center">
        Realtime Counter
      </h1>

      <div className="bg-white shadow-lg rounded-lg p-8 mb-8">
        <div className="text-center mb-8">
          <div className="text-6xl font-bold mb-4">
            {counter?.value || 0}
          </div>
          <p className="text-gray-500">
            Open this page in multiple tabs to see realtime sync!
          </p>
        </div>

        <div className="flex gap-4 justify-center">
          <button
            onClick={() => decrement({ name: "global" })}
            className="bg-red-500 text-white px-8 py-4 rounded-lg text-2xl hover:bg-red-600"
          >
            -
          </button>
          <button
            onClick={() => increment({ name: "global" })}
            className="bg-green-500 text-white px-8 py-4 rounded-lg text-2xl hover:bg-green-600"
          >
            +
          </button>
        </div>
      </div>

      <div className="bg-white shadow-lg rounded-lg p-8">
        <h2 className="text-2xl font-bold mb-4">History</h2>
        <div className="space-y-2">
          {history?.map((entry) => (
            <div
              key={entry._id}
              className="flex items-center justify-between p-2 border-b"
            >
              <span className={
                entry.action === "increment"
                  ? "text-green-600"
                  : "text-red-600"
              }>
                {entry.action === "increment" ? "+" : "-"} 1
              </span>
              <span>
                {entry.previousValue} → {entry.newValue}
              </span>
              <span className="text-gray-500 text-sm">
                {new Date(entry.timestamp).toLocaleTimeString()}
              </span>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
```

### ステップ4: リアルタイム同期の確認

1. ブラウザで複数のタブを開く
2. 一つのタブでインクリメント/デクリメントボタンをクリック
3. 他のタブでもリアルタイムに更新されることを確認

### 🎉 達成したこと

- [x] リアルタイム同期の実装
- [x] 履歴機能
- [x] トランザクショナルな更新

## 💡 学習のポイント

### Queryについて
- 読み取り専用
- 自動的にリアクティブ（データ変更時に再実行）
- キャッシュされる

### Mutationについて
- 書き込み可能
- トランザクション保証
- コンフリクト時は自動リトライ

### リアクティビティ
- `useQuery` を使うと、データが変更されたときに自動的に再レンダリング
- WebSocket経由でリアルタイム更新
- 明示的なポーリングやキャッシュ無効化は不要

## 🚀 次のステップ

基礎をマスターしたら、中級ハンズオンに進みましょう：

→ **次のドキュメント**: `07_hands_on_intermediate.md`

### 追加の練習課題

1. **Todoアプリの拡張**
   - タグ機能の追加
   - 期限設定
   - 優先度設定

2. **カウンターの拡張**
   - 複数のカウンターを管理
   - カウンターのリセット機能
   - 統計情報の表示

3. **新しいアプリ**
   - シンプルな掲示板
   - 投票アプリ
   - メモアプリ
