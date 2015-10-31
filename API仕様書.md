## <a name="mokuji"> 目次
* [ユーザー関連](#user)
  * [ユーザー登録](#register_user)
  * [ログイン](#login)
  * [ユーザー情報更新](#update_user)
  * [ユーザー削除](#delete_user)
  * [ログアウト](#logout)
* [チケット関連](#ticket)
  * [チケット発行](#create_ticket)
  * [チケット一覧を取得](#get_tickets)
  * [チケット詳細を取得](#details_ticket)
  * [チケット更新](#update_ticket)
  * [チケット購入](#buy_ticket)
  * [チケット保存](#stock_ticket)
  * [チケット保存解除](#unstock_ticket)
  * [チケット削除](#delete_ticket)
* [タグ関連](#tag)
  * [カテゴリー一覧を取得](#get_categories)
  * [タグ一覧を取得](#get_tags)
* [レビュー関連](#tag)
  * [レビューを投稿](#create_reviews)
  * [レビュー一覧を取得](#get_reviews)

## <a name="user"> ユーザー関連
### <a name="register_user"> ユーザー登録
**エンドポイント**

210.140.71.3/users (POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/email|string|o|-|hoge@gmail.com|メールアドレス|
|user/password|string|o|-|hogehoge|パスワード|
|user/password_confirmation|string|o|-|hogehoge|パスワード確認|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|id|int|ユーザーID|
|email|string|メールアドレス|
|authentication_token|string|認証トークン|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"user":{"email":"hoge@gmail.com","password":"hogehoge","password_confirmation":"hogehoge"}}' \
"http://210.140.71.3/users"
```

[目次へ](#mokuji)

---

### <a name="login"> ログイン
(認証トークン発行)

**エンドポイント**

210.140.71.3/login (POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/email|string|o|-|hoge@gmail.com|メールアドレス|
|user/password|string|o|-|hogehoge|パスワード|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|id|int|ユーザーID|
|email|string|メールアドレス|
|authentication_token|string|認証トークン|
|username|string|ユーザーネーム|
|last_name|string|名前（姓）|
|first_name|string|名前（名）|
|sex|int|性別（0: 男, 1: 女）|
|introduction|string|自己紹介|
|profile_img_url|string|プロフィール画像のURL|
|header_img_url|string|ヘッダー画像のURL|
|tags|Array|タグの配列|
|tags/id|int|タグID|
|tags/name|string|タグの名前|
|tags/category_id|int|タグのカテゴリーID|
|teached_num|int|教えた数|
|learned_num|int|学んだ数|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"user":{"email":"hoge@gmail.com","password":"hogehoge"}}' \
"http://210.140.71.3/login"
```

[目次へ](#mokuji)

---

### <a name="update_user"> ユーザー情報更新

**エンドポイント**

210.140.71.3/users/【ユーザーID】 (PATCH)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|
|user/email|string|△|-|hoge2@gmail.com|メールアドレス|
|user/username|string|△|-|hoge|ユーザーネーム|
|user/last_name|string|△|-|hogesaki|名前（姓）|
|user/first_name|string|△|-|hogeo|名前（名）|
|user/sex|int|△|-|0|性別（0: 男, 1: 女）|
|user/introduction|string|△|-|hogehogehoge|自己紹介|

* ユーザー情報は更新するパラメータが1つ以上必要

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|id|int|チケットID|
|email|string|メールアドレス|
|username|string|ユーザーネーム|
|last_name|string|名前（姓）|
|first_name|string|名前（名）|
|sex|int|性別（0: 男, 1: 女）|
|introduction|string|自己紹介|
|profile_img_url|string|プロフィール画像のURL|
|header_img_url|string|ヘッダー画像のURL|
|tags|Array|タグの配列|
|tags/id|int|タグID|
|tags/name|string|タグの名前|
|tags/category_id|int|タグのカテゴリーID|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X PATCH \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"},"ticket":{"username":"hoge"}}' \
"http://210.140.71.3/users/1"
```

[目次へ](#mokuji)

---

### <a name="delete_user"> ユーザー削除

**エンドポイント**

210.140.71.3/users/【ユーザーID】 (DELETE)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|message|string|成功した場合は「User was successfully destroyed.」|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X DELETE \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"}}' \
"http://210.140.71.3/users/1"
```

[目次へ](#mokuji)

---

### <a name="logout"> ログアウト
(認証トークン破棄)

**エンドポイント**

210.140.71.3/logout (DELETE)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|message|string|成功した場合は「logout successful.」|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X DELETE \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"}}' \
"http://210.140.71.3/logout"
```

[目次へ](#mokuji)

---

## <a name="ticket"> チケット関連
### <a name="create_ticket"> チケット発行

**エンドポイント**

210.140.71.3/tickets (POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|
|ticket/title|string|o|-|test|タイトル|
|ticket/body|string|o|-|hoge|説明|
|ticket/time|float|o|-|2.0|時間|
|ticket/price|int|o|-|2000|金額|
|ticket/place|string|o|-|shinjuku|場所|
|ticket/beginner|boolean|o|false|true|初心者かどうか|
|ticket/tags|Array|o|-|[1,2,3]|タグの配列|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|id|string|チケットID|
|title|string|タイトル|
|body|string|説明|
|time|float|時間|
|price|int|金額|
|place|string|場所|
|beginner|boolean|初心者かどうか|
|created_at|string|作成日時|
|updated_at|string|更新日時|
|user/id|int|ユーザーID|
|user/username|string|ユーザーネーム|
|user/profile_img_url|string|ユーザーのプロフィール画像URL|
|user/header_img_url|string|ユーザーのヘッダー画像URL|
|tags|Array|タグの配列|
|tags/id|int|タグID|
|tags/name|string|タグの名前|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"},"ticket":{"title":"test","body":"hoge","time":2.0,"price":2000,"place":"shinjuku","beginner":true,"tags":[1,2,3]}}' \
"http://210.140.71.3/tickets"
```

[目次へ](#mokuji)

---

### <a name="get_tickets"> チケット一覧を取得
※認証必要なし(誰でも見られる)

**エンドポイント**

210.140.71.3/tickets (GET)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|sort|string|x|_create_|_price_|ソート条件(_create_, _time_, _price_)|
|order|string|x|d|a|ソート順(a:昇順, b:降順)|
|limit|int|x|10|5|取得する件数の上限|
|offset|int|x|0|10|取得開始位置(10の時は11個目から取得)|
|user_id|int|△(filterの値による)|-|1|ユーザーID|
|filter|string|x|_all_|_learned_|フィルタリング(_all_, _no_bought_, _teached_, _learned_, _stock_)|
|sex|int|x|-|1|性別で絞り込み(指定なし: 全て, 0: 男, 1: 女)|
|tag_id|int|x|-|1|タグIDで絞り込み|
|q|string|x|-|ギター|クエリーで検索|

* ソート条件(sort)について
  * デフォルトは新着順（_create_の降順）
  * ただし、filterが_stock_の時のデフォルトはストック降順（最近ストックされたチケットから並ぶ）
  * _create_以外を指定した場合、指定条件が同じ値のものは新着順にソート
* user_idについて
  * filterが_all_または_no_bought_の時に含まれていると、指定したユーザーが発行したチケットのみに絞られる
  * 含まれていない場合は、全てのユーザーの発行したチケット一覧となる
    * （ログインしていれば、自分のチケットは購入しないので除いた方が良い？）
  * filterが_teached_,_learned_,_stock_の時は、必須パラメータとなる
    * 例(_teached_)：user_idのユーザーが「教えた」チケット一覧
* フィルタリング(filter)について
  * デフォルトは_all_（「全ての」チケット一覧）
  * _no_bought_は「まだ購入されていない」チケット一覧
  * 下記のフィルタリングには**user_idが必要**
    * _teached_（「教えた」チケット一覧）
    * _learned_（「学んだ」チケット一覧）
    * _stock_（「保存」チケット一覧）
      * 「保存」しているチケットが購入された場合は、一覧から消える（購入済みとかを表示するほうが良い？）
* クエリーで検索(q)について
  * チケットのタイトル、内容、タグの名前に部分一致したチケットを全て表示している

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|tickets|Array|チケットの配列|
|tickets/id|int|チケットID|
|tickets/title|string|タイトル|
|tickets/body|string|説明|
|tickets/time|float|時間|
|tickets/price|int|金額|
|tickets/place|string|場所|
|tickets/beginner|boolean|初心者かどうか|
|tickets/created_at|string|作成日時|
|tickets/updated_at|string|更新日時|
|tickets/user/id|int|ユーザーID|
|tickets/user/username|string|ユーザーネーム|
|tickets/user/profile_img_url|string|ユーザーのプロフィール画像URL|
|tickets/user/header_img_url|string|ユーザーのヘッダー画像URL|
|tickets/tags|Array|タグの配列|
|tickets/tags/id|int|タグID|
|tickets/tags/name|string|タグの名前|

**リクエスト例（全てのユーザーが発行した「全ての」チケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"offset":10}' \
"http://210.140.71.3/tickets"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&offset=10

**リクエスト例（指定したユーザーが発行した「まだ購入されていない」チケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"user_id":1,"filter":"no_bought"}' \
"http://210.140.71.3/tickets"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&user_id=1&filter=no_bought

**リクエスト例（指定したユーザーが「学んだ」チケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"user_id":1,"filter":"learned"}' \
"http://210.140.71.3/tickets"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&user_id=1&filter=learned

**リクエスト例（指定したユーザーが「保存」しているチケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"limit":5,"user_id":1,"filter":"stock"}' \
"http://210.140.71.3/tickets"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?limit=5&user_id=1&filter=stock

**リクエスト例（「ギター」というキーワードが含まれている「まだ購入されていない」チケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"filter":"no_bought","q":"ギター"}' \
"http://210.140.71.3/tickets"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&filter=no_bought&q=ギター

[目次へ](#mokuji)

---

### <a name="details_ticket"> チケット詳細を取得
※認証必要なし(誰でも見られる)

**エンドポイント**

210.140.71.3/tickets/【チケットID】 (GET)

**リクエストパラメータ**

なし

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|id|int|チケットID|
|title|string|タイトル|
|body|string|説明|
|time|float|時間|
|price|int|金額|
|place|string|場所|
|beginner|boolean|初心者かどうか|
|created_at|string|作成日時|
|updated_at|string|更新日時|
|user/id|int|ユーザーID|
|user/username|string|ユーザーネーム|
|user/profile_img_url|string|ユーザーのプロフィール画像URL|
|user/header_img_url|string|ユーザーのヘッダー画像URL|
|tags|Array|タグの配列|
|tags/id|int|タグID|
|tags/name|string|タグの名前|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
"http://210.140.71.3/tickets/1"
```
ブラウザで見る場合 : http://210.140.71.3/tickets/1.json

[目次へ](#mokuji)

---

### <a name="update_ticket"> チケット更新

**エンドポイント**

210.140.71.3/tickets/【チケットID】 (PATCH)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|
|ticket/title|string|△|-|updatetest|タイトル(更新後)|
|ticket/body|string|△|-|updatehoge|説明(更新後)|
|ticket/time|float|△|-|2.5|時間(更新後)|
|ticket/price|int|△|-|2500|金額(更新後)|
|ticket/place|string|△|-|shibuya|場所(更新後)|
|ticket/beginner|boolean|△|-|false|初心者かどうか|
|ticket/tags|Array|△|-|[1,2,3]|タグの配列|

* チケット情報は更新するパラメータが1つ以上必要

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|id|int|チケットID|
|title|string|タイトル|
|body|string|説明|
|time|float|時間|
|price|int|金額|
|place|string|場所|
|beginner|boolean|初心者かどうか|
|created_at|string|作成日時|
|updated_at|string|更新日時|
|user/id|int|ユーザーID|
|user/username|string|ユーザーネーム|
|user/profile_img_url|string|ユーザーのプロフィール画像URL|
|user/header_img_url|string|ユーザーのヘッダー画像URL|
|tags|Array|タグの配列|
|tags/id|int|タグID|
|tags/name|string|タグの名前|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X PATCH \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"},"ticket":{"title":"updatetest"}}' \
"http://210.140.71.3/tickets/1"
```

[目次へ](#mokuji)

---

### <a name="buy_ticket"> チケット購入

**エンドポイント**

210.140.71.3/tickets/【チケットID】/buy (PATCH)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|message|string|成功した場合は「Ticket was successfully bought.」|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X PATCH \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"}}' \
"http://210.140.71.3/tickets/6/buy"
```

[目次へ](#mokuji)

---

### <a name="stock_ticket"> チケット保存

**エンドポイント**

210.140.71.3/tickets/【チケットID】/stock (POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|message|string|成功した場合は「Ticket was successfully stocked.」|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"}}' \
"http://210.140.71.3/tickets/6/stock"
```

[目次へ](#mokuji)

---

### <a name="unstock_ticket"> チケット保存解除

**エンドポイント**

210.140.71.3/tickets/【チケットID】/stock (DELETE)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|message|string|成功した場合は「Ticket was successfully unstocked.」|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X DELETE \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"}}' \
"http://210.140.71.3/tickets/6/stock"
```

[目次へ](#mokuji)

---

### <a name="delete_ticket"> チケット削除

**エンドポイント**

210.140.71.3/tickets/【チケットID】 (DELETE)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|message|string|成功した場合は「Ticket was successfully destroyed.」|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X DELETE \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"}}' \
"http://210.140.71.3/tickets/1"
```

[目次へ](#mokuji)

---

## <a name="tag"> タグ関連
### <a name="get_categories"> カテゴリー一覧を取得

**エンドポイント**

210.140.71.3/categories (GET)

**リクエストパラメータ**

なし

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|categories|Array|カテゴリーの配列|
|categories/id|int|カテゴリーID|
|categories/name|string|カテゴリー名|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
"http://210.140.71.3/categories"
```

ブラウザで見る場合 : http://210.140.71.3/categories.json

[目次へ](#mokuji)

---

### <a name="get_tags"> タグ一覧を取得

**エンドポイント**

210.140.71.3/tags (GET)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|category_id|int|x|-|1|カテゴリーID|

* カテゴリーIDについて
  * 含まれていると、指定したカテゴリーのタグのみに絞られる
  * 含まれていない場合は、全てのタグの一覧となる

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|tags|Array|タグの配列|
|tags/id|int|タグID|
|tags/name|string|タグ名|
|tags/category/id|int|カテゴリーID|
|tags/category/name|string|カテゴリー名|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"category_id":1}' \
"http://210.140.71.3/tags"
```

ブラウザで見る場合 : http://210.140.71.3/tags.json?category_id=1

[目次へ](#mokuji)

---

## <a name="review"> レビュー関連
### <a name="create_review"> レビュー投稿

**エンドポイント**

210.140.71.3/rebiews (POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|
|review/score|int|o|-|4|スコア|
|review/comment|string|o|-|arigato|コメント|
|ticket_id|int|o|-|6|チケットID|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|id|string|レビューID|
|score|int|スコア|
|comment|string|コメント|
|from_user/id|int|評価したユーザーID|
|from_user/username|string|評価したユーザーネーム|
|to_user/id|int|評価されたユーザーID|
|to_user/username|string|評価されたユーザーネーム|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"},"review":{"score":4,"comment":"arigato","from_user":{"id":1,"username":"hoge"},"to_user":{"id":2,"username":"fuga"}}' \
"http://210.140.71.3/reviews"
```

[目次へ](#mokuji)

---

### <a name="get_reviews"> レビュー一覧を取得
※認証必要なし(誰でも見られる)

**エンドポイント**

210.140.71.3/reviews (GET)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user_id|int|○|-|1|ユーザーID|

* ソート条件(sort)について
  * デフォルトは新着順（_create_の降順）
  * ただし、filterが_stock_の時のデフォルトはストック降順（最近ストックされたチケットから並ぶ）
  * _create_以外を指定した場合、指定条件が同じ値のものは新着順にソート
* user_idについて
  * filterが_all_または_no_bought_の時に含まれていると、指定したユーザーが発行したチケットのみに絞られる
  * 含まれていない場合は、全てのユーザーの発行したチケット一覧となる
    * （ログインしていれば、自分のチケットは購入しないので除いた方が良い？）
  * filterが_teached_,_learned_,_stock_の時は、必須パラメータとなる
    * 例(_teached_)：user_idのユーザーが「教えた」チケット一覧
* フィルタリング(filter)について
  * デフォルトは_all_（「全ての」チケット一覧）
  * _no_bought_は「まだ購入されていない」チケット一覧
  * 下記のフィルタリングには**user_idが必要**
    * _teached_（「教えた」チケット一覧）
    * _learned_（「学んだ」チケット一覧）
    * _stock_（「保存」チケット一覧）
      * 「保存」しているチケットが購入された場合は、一覧から消える（購入済みとかを表示するほうが良い？）
* クエリーで検索(q)について
  * チケットのタイトル、内容、タグの名前に部分一致したチケットを全て表示している

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|tickets|Array|チケットの配列|
|tickets/id|int|チケットID|
|tickets/title|string|タイトル|
|tickets/body|string|説明|
|tickets/time|float|時間|
|tickets/price|int|金額|
|tickets/place|string|場所|
|tickets/beginner|boolean|初心者かどうか|
|tickets/created_at|string|作成日時|
|tickets/updated_at|string|更新日時|
|tickets/user/id|int|ユーザーID|
|tickets/user/username|string|ユーザーネーム|
|tickets/user/profile_img_url|string|ユーザーのプロフィール画像URL|
|tickets/user/header_img_url|string|ユーザーのヘッダー画像URL|
|tickets/tags|Array|タグの配列|
|tickets/tags/id|int|タグID|
|tickets/tags/name|string|タグの名前|

**リクエスト例（全てのユーザーが発行した「全ての」チケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"offset":10}' \
"http://210.140.71.3/tickets"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&offset=10

**リクエスト例（指定したユーザーが発行した「まだ購入されていない」チケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"user_id":1,"filter":"no_bought"}' \
"http://210.140.71.3/tickets"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&user_id=1&filter=no_bought

**リクエスト例（指定したユーザーが「学んだ」チケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"user_id":1,"filter":"learned"}' \
"http://210.140.71.3/tickets"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&user_id=1&filter=learned

**リクエスト例（指定したユーザーが「保存」しているチケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"limit":5,"user_id":1,"filter":"stock"}' \
"http://210.140.71.3/tickets"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?limit=5&user_id=1&filter=stock

**リクエスト例（「ギター」というキーワードが含まれている「まだ購入されていない」チケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"filter":"no_bought","q":"ギター"}' \
"http://210.140.71.3/tickets"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&filter=no_bought&q=ギター

[目次へ](#mokuji)

---