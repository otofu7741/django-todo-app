# Django × Vanilla JS × PicoCSS ToDoアプリ 基本設計書

## 1. システム概要
本システムは、ユーザー個人または小規模チーム向けのToDo管理Webアプリケーションである。  
Djangoをバックエンドフレームワークとし、フロントエンドはVanilla JavaScript（ES Modules）で構成する。  
UIは軽量CSSフレームワークPicoCSSを採用し、データベースにはPostgreSQLを使用する。

### 構成概要
- **フロント:** Djangoテンプレート + Vanilla JS (ESM) + PicoCSS  
- **バックエンド:** Django 5.2 + Django REST Framework  
- **DB:** PostgreSQL  
- **Webサーバ:** Nginx + uWSGI  
- **認証:** Django Session認証  
- **API:** `/api/` 配下にRESTエンドポイントを実装  

---

## 2. 技術構成

| 項目             | 内容                                               |
| ---------------- | -------------------------------------------------- |
| OS               | Linux（本番環境） / Windows（開発環境）            |
| Webサーバ        | Nginx                                              |
| WSGIサーバ       | uWSGI                                              |
| アプリケーション | Django 5.2                                         |
| DB               | PostgreSQL 17                                      |
| 認証方式         | Django Session認証                                 |
| フロント         | Vanilla JS (ES Modules)                            |
| スタイル         | PicoCSS                                            |
| 通信方式         | JSON over HTTPS                                    |
| 静的/メディア    | `static/`, `media/` を分離してNginx配信            |
| ロギング         | Django標準logging設定                              |
| テスト           | Django TestCase / JS側はfetchモックによるE2Eテスト |

---

## 3. 機能要件
- [ ] ユーザー登録・ログイン（Django標準Auth利用）  
- [ ] タスク作成／編集／削除  
- [ ] 完了／未完了切り替え  
- [ ] 期限・タグ管理  
- [ ] フィルタリング（完了/未完・タグ）  
- [ ] API `/api/todos/` のREST実装（GET/POST/PUT/DELETE）  
- [ ] CSRF保護＋セッション認証維持  
- [ ] フロント側fetch通信でUI自動更新  

---

## 4. URL / API設計

| 種別 | エンドポイント        | メソッド | 機能             | リクエストボディ                 | レスポンス                                |
| ---- | --------------------- | -------- | ---------------- | -------------------------------- | ----------------------------------------- |
| HTML | `/`                   | GET      | ToDo一覧表示     | -                                | HTML                                      |
| HTML | `/accounts/login/`    | GET/POST | ログイン画面     | username, password               | HTML / redirect                           |
| HTML | `/accounts/logout/`   | POST     | ログアウト       | -                                | redirect                                  |
| HTML | `/accounts/register/` | GET/POST | ユーザー登録     | username, email, password        | HTML / redirect                           |
| API  | `/api/todos/`         | GET      | タスク一覧取得   | -                                | `[{Todo}, ...]`                           |
| API  | `/api/todos/`         | POST     | タスク新規登録   | `{title, description, due_date}` | `{Todo}` (201)                            |
| API  | `/api/todos/<id>/`    | GET      | タスク詳細取得   | -                                | `{Todo}`                                  |
| API  | `/api/todos/<id>/`    | PUT      | タスク更新       | `{title, description, ...}`      | `{Todo}` (200)                            |
| API  | `/api/todos/<id>/`    | PATCH    | タスク部分更新   | `{is_done: true}`                | `{Todo}` (200)                            |
| API  | `/api/todos/<id>/`    | DELETE   | タスク削除       | -                                | `{}` (204)                                |
| API  | `/api/auth/status/`   | GET      | ログイン状態確認 | -                                | `{is_authenticated: bool, username: str}` |

### クエリパラメータ設計
| パラメータ | 型   | 説明             | 例                                 |
| ---------- | ---- | ---------------- | ---------------------------------- |
| is_done    | bool | 完了状態フィルタ | `/api/todos/?is_done=true`         |
| ordering   | str  | ソート順         | `/api/todos/?ordering=-created_at` |
| search     | str  | タイトル検索     | `/api/todos/?search=買い物`        |

---

## 5. モデル設計

### Todoモデル
| フィールド名 | 型                               | 説明         |
| ------------ | -------------------------------- | ------------ |
| id           | AutoField                        | 主キー       |
| user         | ForeignKey(User)                 | 所有ユーザー |
| title        | CharField(100)                   | タスク名     |
| description  | TextField(blank=True)            | 詳細説明     |
| due_date     | DateField(null=True, blank=True) | 期限日       |
| is_done      | BooleanField(default=False)      | 完了フラグ   |
| created_at   | DateTimeField(auto_now_add=True) | 作成日時     |
| updated_at   | DateTimeField(auto_now=True)     | 更新日時     |

---

## 6. フロント構成

### ディレクトリ構成
```
django-todo-app/
├── docker-compose.yml
├── Dockerfile
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md
├── docker/
│   ├── nginx/
│   │   ├── Dockerfile
│   │   └── nginx.conf
│   └── postgres/
│       └── init.sql
├── app/
│   ├── manage.py
│   ├── config/
│   │   ├── __init__.py
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── wsgi.py
│   │   └── asgi.py
│   ├── todos/
│   │   ├── __init__.py
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── serializers.py
│   │   ├── urls.py
│   │   ├── admin.py
│   │   └── tests.py
│   ├── static/
│   │   ├── js/
│   │   │   ├── main.js
│   │   │   ├── api.js
│   │   │   └── todo/
│   │   │       ├── list.js
│   │   │       ├── create.js
│   │   │       └── update.js
│   │   └── css/
│   │       └── style.css
│   ├── templates/
│   │   ├── base.html
│   │   ├── components/
│   │   │   ├── navbar.html
│   │   │   ├── footer.html
│   │   │   ├── form_errors.html
│   │   │   └── todo_card.html
│   │   └── todos/
│   │       └── list.html
│   └── media/
└── logs/
    └── django.log
```

### ES Modules構成例
```html
<script type="module" src="{% static 'js/main.js' %}"></script>
````

`main.js`

```js
import { initTodoList } from './todo/list.js';

document.addEventListener('DOMContentLoaded', () => {
  initTodoList();
});
```

### PicoCSS読み込み
CDN経由で読み込み、カスタムスタイルは`static/css/style.css`で上書き

```html
<!-- templates/base.html -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
<link rel="stylesheet" href="{% static 'css/style.css' %}">
```

### テンプレートコンポーネント設計

#### コンポーネントディレクトリ構成
```
templates/
├── base.html                    # ベーステンプレート
├── components/                  # 共通コンポーネント
│   ├── navbar.html             # ナビゲーションバー
│   ├── footer.html             # フッター
│   ├── form_errors.html        # フォームエラー表示
│   └── todo_card.html          # Todoカード（一覧用）
└── todos/                       # Todoアプリ固有
    └── list.html               # Todo一覧ページ
```

#### コンポーネントの使用方法
```html
<!-- templates/base.html -->
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>{% block title %}ToDo App{% endblock %}</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@picocss/pico@2/css/pico.min.css">
    <link rel="stylesheet" href="{% static 'css/style.css' %}">
</head>
<body>
    {% include 'components/navbar.html' %}
    
    <main class="container">
        {% block content %}{% endblock %}
    </main>
    
    {% include 'components/footer.html' %}
    
    {% block scripts %}{% endblock %}
</body>
</html>
```

```html
<!-- templates/todos/list.html -->
{% extends 'base.html' %}

{% block content %}
<h1>ToDo一覧</h1>

<div id="error-container">
    {% include 'components/form_errors.html' %}
</div>

<div id="todo-list">
    {% for todo in todos %}
        {% include 'components/todo_card.html' with todo=todo %}
    {% endfor %}
</div>
{% endblock %}
```

#### コンポーネントの責務
| コンポーネント     | 責務                                         | プロパティ              |
| ------------------ | -------------------------------------------- | ----------------------- |
| `navbar.html`      | サイト共通ヘッダー、ログイン状態表示         | `user.is_authenticated` |
| `footer.html`      | サイト共通フッター、著作権表示               | なし                    |
| `form_errors.html` | バリデーションエラー・通知メッセージ表示     | `errors`, `messages`    |
| `todo_card.html`   | Todo単体の表示（タイトル、期限、完了ボタン） | `todo` オブジェクト     |

### フロントエンド状態管理設計

#### 状態管理方針
- **グローバル状態なし**（Vanillaのため）
- DOM を Single Source of Truth として扱う
- API レスポンスを即座に DOM に反映

#### データフロー
```
User Action → Event Handler → API Call → Response → DOM Update
```

#### API通信層の責務分離
```
api.js          : fetch wrapper、CSRF token管理、エラーハンドリング
todo/list.js    : 一覧表示、フィルタリング、DOM操作
todo/create.js  : 作成フォーム、バリデーション
todo/update.js  : 編集・削除、楽観的UI更新
```

#### 楽観的UI更新方針
1. ユーザー操作 → 即座にDOM更新
2. API送信 → バックグラウンド
3. エラー時 → DOM を元に戻す + エラー表示
4. 成功時 → 何もしない（既にDOM更新済み）

### テンプレートコンポーネントとJSモジュールの役割分担

#### HTMLテンプレートコンポーネント（Django側）の責務
| コンポーネント     | 責務                                 | レンダリング |
| ------------------ | ------------------------------------ | ------------ |
| `navbar.html`      | 静的なヘッダー構造、ユーザー情報表示 | SSR          |
| `footer.html`      | 静的なフッター構造                   | SSR          |
| `form_errors.html` | エラーメッセージの構造テンプレート   | SSR/CSR共用  |
| `todo_card.html`   | Todoカードの初期HTML構造             | SSR/CSR共用  |

**特徴：**
- サーバーサイドレンダリング（初回ページロード）
- SEO対応、Django変数の埋め込み（`{{ user.username }}`）
- 静的コンテンツの生成

#### JavaScriptモジュール（フロント側）の責務
| モジュール       | 責務                                     | レンダリング |
| ---------------- | ---------------------------------------- | ------------ |
| `api.js`         | API通信の抽象化、CSRF/エラーハンドリング | -            |
| `todo/list.js`   | Todo一覧の動的更新、フィルタリング       | CSR          |
| `todo/create.js` | Todo作成、フォーム送信、バリデーション   | CSR          |
| `todo/update.js` | Todo編集・削除、楽観的UI更新             | CSR          |

**特徴：**
- クライアントサイドレンダリング（動的更新）
- ユーザーインタラクション処理
- API通信後のDOM操作

#### 連携パターン

**パターン1: 初回ページロード（SSR → JS初期化）**
```
1. Django: templates/todos/list.html でレンダリング
   └─ {% for todo in todos %}
       └─ {% include 'components/todo_card.html' %}
2. ブラウザ: HTMLを受信・表示
3. JS: todo/list.js が起動
   └─ 各.todo-cardにイベントリスナーを設定
```

**パターン2: Todo作成（JS → DOM生成）**
```
1. ユーザー: フォーム入力 → 送信ボタンクリック
2. JS: create.js が fetch('/api/todos/', {...})
3. JS: レスポンス受信 → todo_card.html と同じ構造のHTMLを生成
4. JS: リストに新しいカードを追加（ページリロードなし）
```

**パターン3: Todo完了切り替え（JS → 部分更新）**
```
1. ユーザー: 完了チェックボックスをクリック
2. JS: update.js が即座にDOM更新（楽観的UI）
3. JS: fetch('/api/todos/<id>/', { method: 'PATCH', ... })
4. エラー時: DOMを元に戻す + エラー表示
```

#### テンプレートとJSのHTML構造統一方針

**課題：** SSR用の`todo_card.html`とJS用のHTML生成関数の整合性を保つ必要がある。

**解決策：以下の3つのアプローチから選択**

---

### 🔵 アプローチ1: API経由でHTMLフラグメントを取得（推奨）

#### メリット
- ✅ **完全な一貫性**：HTMLはDjangoテンプレートのみで管理
- ✅ **保守性が高い**：テンプレート修正だけで済む
- ✅ **Django変数が使える**：`{% if %}`、`{% url %}`等が利用可能

#### 実装方針
```python
# todos/views.py
from django.template.loader import render_to_string
from django.http import JsonResponse

class TodoViewSet(viewsets.ModelViewSet):
    # ...
    
    def create(self, request):
        serializer = self.get_serializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        todo = serializer.save()
        
        # HTMLフラグメントを生成
        html = render_to_string('components/todo_card.html', {
            'todo': todo,
            'user': request.user
        })
        
        return JsonResponse({
            'todo': serializer.data,
            'html': html  # ← HTMLも一緒に返す
        }, status=201)
```

```javascript
// static/js/todo/create.js
async function createTodo(data) {
  const response = await api.post('/api/todos/', data);
  const { todo, html } = response;
  
  // DjangoがレンダリングしたHTMLをそのまま挿入
  const listContainer = document.getElementById('todo-list');
  listContainer.insertAdjacentHTML('beforeend', html);
  
  // イベントリスナーを新しい要素に設定
  attachEventListeners(listContainer.lastElementChild);
}
```

**デメリット：**
- サーバー負荷がわずかに増加（HTMLレンダリング）
- レスポンスサイズが大きくなる

---

### 🟢 アプローチ2: `<template>`タグで共通化

#### メリット
- ✅ **完全な一貫性**：HTMLは1箇所のみ
- ✅ **クライアント側で完結**：サーバー負荷なし
- ✅ **再利用が簡単**：`cloneNode()`で複製

#### 実装方針
```html
<!-- templates/todos/list.html -->
{% extends 'base.html' %}

{% block content %}
<h1>ToDo一覧</h1>

<!-- テンプレート定義 -->
<template id="todo-card-template">
  <article class="todo-card" data-id="">
    <header>
      <h3 class="todo-title"></h3>
      <time class="todo-due-date"></time>
    </header>
    <p class="todo-description"></p>
    <footer>
      <label>
        <input type="checkbox" class="todo-checkbox">
        完了
      </label>
      <button class="todo-delete-btn" aria-label="削除">🗑️</button>
    </footer>
  </article>
</template>

<!-- 初期データはSSRでレンダリング -->
<div id="todo-list">
  {% for todo in todos %}
    {% include 'components/todo_card.html' %}
  {% endfor %}
</div>
{% endblock %}
```

```html
<!-- templates/components/todo_card.html -->
<!-- ⚠️ template要素と同じ構造を維持 -->
<article class="todo-card" data-id="{{ todo.id }}">
  <header>
    <h3 class="todo-title">{{ todo.title }}</h3>
    <time class="todo-due-date">{{ todo.due_date|date:"Y-m-d" }}</time>
  </header>
  <p class="todo-description">{{ todo.description }}</p>
  <footer>
    <label>
      <input type="checkbox" class="todo-checkbox" {% if todo.is_done %}checked{% endif %}>
      完了
    </label>
    <button class="todo-delete-btn" aria-label="削除">🗑️</button>
  </footer>
</article>
```

```javascript
// static/js/todo/create.js
function createTodoCard(todo) {
  // テンプレートをクローン
  const template = document.getElementById('todo-card-template');
  const card = template.content.cloneNode(true);
  
  // データを設定
  const article = card.querySelector('.todo-card');
  article.dataset.id = todo.id;
  card.querySelector('.todo-title').textContent = todo.title;
  card.querySelector('.todo-description').textContent = todo.description;
  card.querySelector('.todo-due-date').textContent = todo.due_date || '';
  card.querySelector('.todo-checkbox').checked = todo.is_done;
  
  return card;
}

async function createTodo(data) {
  const response = await api.post('/api/todos/', data);
  const card = createTodoCard(response.todo);
  
  document.getElementById('todo-list').appendChild(card);
  attachEventListeners(card.querySelector('.todo-card'));
}
```

**デメリット：**
- `todo_card.html`と`<template>`の2箇所を同期する必要がある
- （→ テストで検証可能）

---

### 🟡 アプローチ3: データ属性駆動で構造を単純化

#### メリット
- ✅ **構造が単純**：複雑なHTML生成が不要
- ✅ **差分更新が容易**：属性を変更するだけ

#### 実装方針
```html
<!-- templates/components/todo_card.html -->
<article class="todo-card" 
         data-id="{{ todo.id }}"
         data-title="{{ todo.title }}"
         data-description="{{ todo.description }}"
         data-due-date="{{ todo.due_date }}"
         data-is-done="{{ todo.is_done|yesno:'true,false' }}">
  <!-- HTMLはJSで構築 -->
</article>

<script type="module">
  // 初期レンダリング（ページロード時に全カードを描画）
  document.querySelectorAll('.todo-card').forEach(card => {
    renderTodoCard(card);
  });
</script>
```

```javascript
// static/js/todo/render.js
export function renderTodoCard(cardElement) {
  const { id, title, description, dueDate, isDone } = cardElement.dataset;
  
  cardElement.innerHTML = `
    <header>
      <h3>${title}</h3>
      ${dueDate ? `<time>${dueDate}</time>` : ''}
    </header>
    <p>${description}</p>
    <footer>
      <label>
        <input type="checkbox" ${isDone === 'true' ? 'checked' : ''}>
        完了
      </label>
      <button class="delete-btn">🗑️</button>
    </footer>
  `;
}

// 新規作成時
function createTodoCard(todo) {
  const article = document.createElement('article');
  article.className = 'todo-card';
  article.dataset.id = todo.id;
  article.dataset.title = todo.title;
  article.dataset.description = todo.description;
  article.dataset.dueDate = todo.due_date || '';
  article.dataset.isDone = todo.is_done;
  
  renderTodoCard(article);
  return article;
}
```

**デメリット：**
- SSRの利点が薄れる（SEOには問題なし）
- 初期表示で再レンダリングが発生

---

### 📊 アプローチ比較表

| 項目           | アプローチ1（API返却） | アプローチ2（template） | アプローチ3（データ駆動） |
| -------------- | ---------------------- | ----------------------- | ------------------------- |
| 一貫性         | ⭐⭐⭐                    | ⭐⭐                      | ⭐⭐⭐                       |
| 保守性         | ⭐⭐⭐                    | ⭐⭐                      | ⭐⭐⭐                       |
| パフォーマンス | ⭐⭐                     | ⭐⭐⭐                     | ⭐⭐                        |
| 実装コスト     | 低                     | 中                      | 低                        |
| サーバー負荷   | 中                     | 低                      | 低                        |
| SEO            | ⭐⭐⭐                    | ⭐⭐⭐                     | ⭐⭐                        |
| Django機能活用 | ⭐⭐⭐                    | ⭐⭐                      | ⭐                         |

### 🎯 推奨アプローチ

**このプロジェクトでは「アプローチ1（API経由でHTML返却）」を推奨**

**理由：**
1. Djangoテンプレートの一元管理で保守性が最高
2. `{% url %}`、`{% static %}`等のDjango機能が使える
3. 実装が最もシンプル（JSでHTML文字列を書かなくて良い）
4. テストが容易（テンプレートのみテストすれば良い）

**実装時の注意点：**
```python
# todos/serializers.py
class TodoSerializer(serializers.ModelSerializer):
    html = serializers.SerializerMethodField()
    
    class Meta:
        model = Todo
        fields = ['id', 'title', 'description', 'due_date', 
                  'is_done', 'created_at', 'updated_at', 'html']
        read_only_fields = ['id', 'created_at', 'updated_at', 'html']
    
    def get_html(self, obj):
        request = self.context.get('request')
        return render_to_string('components/todo_card.html', {
            'todo': obj,
            'user': request.user if request else None
        })
```

---

## 7. 認証・認可設計

### 認証方式
- Django Session認証を採用
- Cookie-based session（`sessionid` cookie）
- CSRF保護必須

### URL設計（認証関連）
| エンドポイント        | メソッド | 機能         | 認証 |
| --------------------- | -------- | ------------ | ---- |
| `/accounts/login/`    | GET/POST | ログイン画面 | 不要 |
| `/accounts/logout/`   | POST     | ログアウト   | 必要 |
| `/accounts/register/` | GET/POST | ユーザー登録 | 不要 |
| `/api/auth/status/`   | GET      | ログイン状態 | 不要 |

### セッション設定方針
```python
# settings.py（設定方針）
SESSION_COOKIE_AGE = 1209600  # 2週間
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SECURE = True  # 本番環境のみ
SESSION_COOKIE_SAMESITE = 'Lax'
SESSION_SAVE_EVERY_REQUEST = False
```

### API認証フロー
1. フロントから `/api/todos/` へリクエスト
2. Django middleware でセッション検証
3. 未認証の場合 → 401 JSON レスポンス
4. 認証済みの場合 → ユーザー固有データを返却

### 認可ルール
- 各Todoは作成者（user）のみが閲覧・編集・削除可能
- ViewSet/APIViewで `request.user` によるフィルタリング必須

---

## 8. エラーハンドリング設計

### APIエラーレスポンス形式の統一
```json
{
  "error": "エラーの種別",
  "message": "ユーザー向けメッセージ",
  "details": {
    "field_name": ["具体的なエラー内容"]
  }
}
```

### HTTPステータスコード設計
| コード | 用途                             | 例                     |
| ------ | -------------------------------- | ---------------------- |
| 200    | 成功（取得/更新）                | GET/PUT成功            |
| 201    | 作成成功                         | POST成功               |
| 204    | 削除成功（レスポンスボディなし） | DELETE成功             |
| 400    | バリデーションエラー             | 不正なリクエストボディ |
| 401    | 認証エラー                       | 未ログイン             |
| 403    | 認可エラー                       | 他人のTodo編集試行     |
| 404    | リソース不存在                   | 存在しないTodo ID      |
| 500    | サーバーエラー                   | 予期しないエラー       |

### フロント側エラー表示方針
- API エラーは画面上部にトースト通知
- バリデーションエラーは各フォームフィールド下に表示
- ネットワークエラーは再試行ボタン付き通知

### ログ出力レベル
- INFO: API正常リクエスト
- WARNING: バリデーションエラー、401/403
- ERROR: 500エラー、例外発生
- CRITICAL: DB接続エラー等

---

## 9. バリデーション設計

### フロント側バリデーション（UX向上）
| フィールド  | ルール                           |
| ----------- | -------------------------------- |
| title       | 必須、1-100文字、空白のみ不可    |
| description | 任意、1000文字以内               |
| due_date    | 任意、YYYY-MM-DD形式、過去日不可 |
| is_done     | boolean                          |

### バックエンド側バリデーション（セキュリティ）
```python
# todos/serializers.py（設計方針）
class TodoSerializer(serializers.ModelSerializer):
    class Meta:
        model = Todo
        fields = ['id', 'title', 'description', 'due_date', 'is_done', 
                  'created_at', 'updated_at']
        read_only_fields = ['id', 'created_at', 'updated_at']
    
    # バリデーションルール:
    # - title: 必須、strip後に1文字以上
    # - due_date: 未来日のみ許可
    # - XSS対策: Django標準のエスケープ処理に依存
```

### サニタイゼーション方針
- HTML入力は許可しない（plain textのみ）
- Django template auto-escape に依存
- DRF の JSON レスポンスは自動エスケープ

---

## 10. データアクセス層設計

### ORM使用方針
- 生SQLは原則使用しない
- Django ORMのQuerySetを活用
- N+1問題防止: `select_related()`, `prefetch_related()` 使用

### クエリ最適化方針
```python
# todos/views.py（設計方針）
# ユーザーのTodo一覧取得
Todo.objects.filter(user=request.user).select_related('user')

# 完了/未完フィルタ
Todo.objects.filter(user=request.user, is_done=False)

# 期限日ソート
Todo.objects.filter(user=request.user).order_by('due_date', '-created_at')
```

### トランザクション方針
- 単一モデルのCRUD: 自動トランザクション
- 複数モデル操作時: `@transaction.atomic` デコレータ使用
- API の POST/PUT/DELETE は atomic 必須

---

## 11. ロギング設定例

`settings.py`

```python
LOGGING = {
    'version': 1,
    'disable_existing_loggers': False,
    'handlers': {
        'file': {
            'class': 'logging.FileHandler',
            'filename': BASE_DIR / 'logs/django.log',
        },
    },
    'loggers': {
        'django': {
            'handlers': ['file'],
            'level': 'INFO',
        },
    },
}
```

---

## 12. デプロイ構成

### コンテナ構成
```
docker-todo-app/
├── docker-compose.yml
├── Dockerfile
├── docker/
│   ├── nginx/
│   │   ├── Dockerfile
│   │   └── nginx.conf
│   └── postgres/
│       └── init.sql
└── app/
```

### docker-compose.yml 設計
```yaml
version: '3.8'

services:
  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./docker/postgres/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5

  web:
    build: .
    command: uwsgi --ini uwsgi.ini
    volumes:
      - ./app:/app
      - static_volume:/app/static
      - media_volume:/app/media
      - ./logs:/app/logs
    depends_on:
      db:
        condition: service_healthy
    env_file:
      - .env
    expose:
      - "8000"
    healthcheck:
      test: ["CMD", "uwsgi_curl", "127.0.0.1:8000"]
      interval: 30s
      timeout: 10s
      retries: 3

  nginx:
    build: ./docker/nginx
    volumes:
      - static_volume:/app/static
      - media_volume:/app/media
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - web

volumes:
  postgres_data:
  static_volume:
  media_volume:
```

### Dockerfile設計方針
```dockerfile
# Multi-stage build
FROM python:3.11-slim as builder
# 依存インストール

FROM python:3.11-slim
# アプリケーション配置
# 非rootユーザーで実行
# ヘルスチェック設定
```

### ネットワーク設計
- デフォルトブリッジネットワーク使用
- コンテナ間通信: サービス名で名前解決
- 外部公開: nginx のみ（80/443）

### 構成図

```
[Client Browser]
       │
   HTTPS
       │
   [Nginx]
       │
   uwsgi_pass
       │
   [uWSGI] ── [Django App]
       │
   [PostgreSQL]
```

### 配置例

```
/srv/todo_app/
  ├─ app/                # Djangoアプリケーション
  ├─ static/             # collectstatic出力先
  ├─ media/
  ├─ venv/
  ├─ uwsgi.ini
  └─ nginx.conf
```

### uWSGI設定例（`uwsgi.ini`）

```ini
[uwsgi]
chdir = /srv/todo_app/app
module = app.wsgi:application
master = true
processes = 4
socket = /run/uwsgi/todo_app.sock
chmod-socket = 660
vacuum = true
die-on-term = true
```

### Nginx設定例（`/etc/nginx/conf.d/todo_app.conf`）

```nginx
server {
    listen 80;
    server_name example.com;

    location /static/ {
        alias /srv/todo_app/static/;
    }

    location /media/ {
        alias /srv/todo_app/media/;
    }

    location / {
        include uwsgi_params;
        uwsgi_pass unix:/run/uwsgi/todo_app.sock;
    }
}
```

---

## 13. 環境変数設計

### .env.example
```env
# Django
SECRET_KEY=your-secret-key-here
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1

# Database
POSTGRES_DB=todo_db
POSTGRES_USER=todo_user
POSTGRES_PASSWORD=secure_password
POSTGRES_HOST=db
POSTGRES_PORT=5432

# uWSGI
UWSGI_PROCESSES=4
UWSGI_THREADS=2
```

---

## 14. マイグレーション・初期データ設計

### マイグレーション方針
- `makemigrations` → `migrate` の標準フロー
- カスタムマイグレーションは最小限
- スキーマ変更時は下位互換性を考慮

### 初期データ（開発環境）
```python
# todos/management/commands/create_sample_data.py
# - テストユーザー作成（admin/admin）
# - サンプルTodo 10件
# - 完了/未完を混在
```

### デプロイ時のマイグレーション
```bash
# docker-compose.yml の entrypoint
#!/bin/bash
python manage.py migrate --noinput
python manage.py collectstatic --noinput
exec uwsgi --ini uwsgi.ini
```

---

## 15. テスト方針

### テストカバレッジ目標
- Model: 100%
- View/API: 90%以上
- JavaScript: 主要機能のみ（80%目標）

### 単体テスト設計
```python
# todos/tests/test_models.py
class TodoModelTestCase(TestCase):
    # - 必須フィールドのバリデーション
    # - user との外部キー関係
    # - __str__ メソッド
    # - デフォルト値検証

# todos/tests/test_serializers.py
class TodoSerializerTestCase(TestCase):
    # - 正常系シリアライズ
    # - バリデーションエラー
    # - read_only_fields 検証
```

### APIテスト設計
```python
# todos/tests/test_api.py
class TodoAPITestCase(APITestCase):
    # GET /api/todos/ - 一覧取得
    # POST /api/todos/ - 作成
    # PUT /api/todos/<id>/ - 更新
    # DELETE /api/todos/<id>/ - 削除
    # 認証なし時の401エラー
    # 他人のTodo編集時の403エラー
```

### E2Eテスト設計方針
- Selenium / Playwright は導入しない（初期）
- Django の LiveServerTestCase で基本動作確認
- JavaScript は手動テスト中心

---

## 16. パフォーマンス設計

### フロント最適化方針
- JS/CSS の minify（本番環境）
- 画像最適化（将来の拡張時）
- DOM操作の最小化（DocumentFragment使用）
- debounce/throttle（検索フィルタ等）

### バックエンド最適化方針
- Django Debug Toolbar（開発環境のみ）
- クエリ数監視（django-silk 検討）
- ページネーション（一覧が100件超える場合）
- DB インデックス設計:
  ```python
  class Todo(models.Model):
      # ...
      class Meta:
          indexes = [
              models.Index(fields=['user', '-created_at']),
              models.Index(fields=['user', 'is_done']),
          ]
  ```

### キャッシュ戦略（将来の拡張）
- 静的ファイル: Nginx でキャッシュ（max-age: 1年）
- API レスポンス: キャッシュしない（常に最新データ）
- セッション: DB または Redis

---

## 17. 今後の拡張計画

* タグモデルの分離（ManyToMany対応）
* 通知機能（WebSocketまたはメール）
* 履歴ログ管理
* CI/CD導入（GitHub Actions + pytest）
* Sentry等の監視ツール導入

---

## 18. 保守・運用

* ログローテーション: `logrotate` による週次圧縮
* DBバックアップ: `pg_dump` + cron
* 静的ファイル更新時: `collectstatic` → Nginxキャッシュクリア
* セキュリティ更新: `pip-audit` による依存監査

---

## 19. セキュリティ設計

### CSRF保護
- DjangoのCSRFトークンをcookieに設定
- fetch時に`X-CSRFToken`ヘッダーで送信

```javascript
// api.js
function getCsrfToken() {
  return document.cookie
    .split('; ')
    .find(row => row.startsWith('csrftoken='))
    ?.split('=')[1];
}
```

### CORS設定（開発環境）
```python
# settings.py
CORS_ALLOWED_ORIGINS = [
    "http://localhost:8080",
]
```

### セキュリティヘッダー
```python
# settings.py（本番環境）
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
X_FRAME_OPTIONS = 'DENY'
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_BROWSER_XSS_FILTER = True
```

