# Turbo Streamの仕組み解説

このドキュメントでは、Turbo Frameで表示した編集フォームを、Turbo Streamで元の表示に戻す仕組みを解説する。

## 全体の流れ

```
[編集ボタン押下] → [edit画面表示(turbo_frame)] → [フォーム送信] → [update処理] → [turbo_streamで置換]
```

## 1. 最初の状態：一覧の各行

`app/views/cats/_cat.html.haml`:

```haml
= turbo_frame_tag cat do
  .row.py-2.border-bottom
    ...
    = link_to '編集', edit_cat_path(cat), class: 'btn btn-primary'
```

**ポイント**：`turbo_frame_tag cat` は、HTMLで `<turbo-frame id="cat_1">` のようなものを生成する。`cat`がモデルオブジェクトなので、`dom_id(cat)` → `"cat_1"` のようなIDになる。

## 2. 編集ボタンを押したとき

リンクが`turbo-frame`内にあるため、**Turboが自動的にAjaxリクエスト**を送る。

サーバーは `app/views/cats/edit.html.haml` を返す:

```haml
= turbo_frame_tag @cat do
  = render "form", cat: @cat
```

**重要**：ここも`turbo_frame_tag @cat`で囲んでいるため、**同じID**（例：`cat_1`）になる。

**Turbo Frameのルール**：レスポンス内の同じIDのturbo-frameを見つけて、元の場所に**自動的に入れ替える**。

結果：一覧の行がフォームに置き換わる。

## 3. フォーム送信時

`app/views/cats/_form.html.haml` のフォームを送信すると：

1. `PATCH /cats/:id` にリクエストが送られる
2. **リクエストヘッダー**に `Accept: text/vnd.turbo-stream.html` が含まれる（Turboが自動で付与）

## 4. Railsのレスポンス選択

`app/controllers/cats_controller.rb` の`update`アクション:

```ruby
def update
  if @cat.update(cat_params)
    # redirect_to がコメントアウトされている
  else
    render :edit, status: :unprocessable_content
  end
end
```

**ここが重要**：成功時に何も`render`や`redirect_to`を書いていない。

Railsは「暗黙のrender」を行う：
- アクション名と同じビューを探す → `update.xxx`
- リクエストの`Accept`ヘッダーを見て、対応するフォーマットを選ぶ

Turboからのリクエストは`text/vnd.turbo-stream.html`を要求しているため、Railsは **`update.turbo_stream.haml`** を選択する。

## 5. Turbo Streamのレスポンス

`app/views/cats/update.turbo_stream.haml`:

```haml
= turbo_stream.replace @cat
```

これが生成するHTML:

```html
<turbo-stream action="replace" target="cat_1">
  <template>
    <!-- _cat.html.hamlの内容がここに入る -->
  </template>
</turbo-stream>
```

**`turbo_stream.replace @cat`の動作**：
1. `action="replace"` → 置換操作
2. `target="cat_1"` → `dom_id(@cat)`で自動生成されるID
3. 中身を指定していないため、**自動的に同名のパーシャル**`_cat.html.haml`をレンダリング

## 6. ブラウザ側の処理

Turboがこのレスポンスを受け取ると：

1. `<turbo-stream>`タグを解析
2. `action="replace"`と`target="cat_1"`を読み取る
3. ページ内の`id="cat_1"`の要素を探す
4. `<template>`の中身で**置き換える**

結果：フォームが表示されていた場所が、更新後の`_cat.html.haml`（通常の行表示）に戻る。

## まとめ

| ステップ | 仕組み |
|---------|--------|
| 編集ボタン | Turbo Frameが同じIDのフレームを入れ替え |
| フォーム送信 | Turboが`Accept`ヘッダーを自動付与 |
| コントローラ | 暗黙のrenderで`turbo_stream`フォーマットを選択 |
| レスポンス | `turbo_stream.replace`が`<turbo-stream>`タグを生成 |
| ブラウザ | Turboが`<turbo-stream>`を解釈してDOMを操作 |

**キモ**は、Turboが「リクエストヘッダー」と「レスポンスのContent-Type」を自動で調整してくれることと、Railsの「暗黙のrender」が協調して動いていること。

## Turbo Frame vs Turbo Stream

| 項目 | Turbo Frame | Turbo Stream |
|------|-------------|--------------|
| 用途 | ページの一部を入れ替え | 複数箇所の更新、追加、削除 |
| トリガー | リンク/フォームがframe内にある | サーバーからの明示的なレスポンス |
| 対象 | 同じIDのframe同士 | 任意のDOM要素 |
| アクション | 置換のみ | replace, append, prepend, remove, etc. |

---

## tajiの言語化

### Turbo Frame時の動作

updateアクションに`redirect_to`の指定があったから、リダイレクト先のビュー（例：index）が返される。Turbo Frameは返ってきたHTML全体から「同じIDのturbo-frame」だけを探して入れ替える。

**注意点**：この方法だと、サーバー側はindex全体をレンダリングしているのに、ブラウザ側は該当のframeだけを使う。無駄が多い。

### Turbo Stream時の動作

updateアクションに`redirect_to`の指定がないが、Railsの暗黙的なrenderにより`views/`ディレクトリ配下の`update.turbo_stream.haml`を探しに行く。

その中で`turbo_stream.replace @cat`が指定されているので、Railsは自動的に`_cat.html.haml`をレンダリングして、そのHTMLを`<turbo-stream>`タグで包んで返す。

### 効率の比較

| 方式 | サーバーの処理 | 効率 |
|------|---------------|------|
| Turbo Frame + redirect | index全体をレンダリング→frameだけ使う | 無駄が多い |
| Turbo Stream | 該当の`_cat`だけレンダリング | 効率的 |

Turbo Streamに置き換えることで、必要最小限のHTMLだけをやり取りできるようになった。
