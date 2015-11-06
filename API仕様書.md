## <a name="mokuji"> 目次
* [ユーザー関連](#user)
  * [ユーザー登録](#register_user)
  * [ログイン](#login)
  * [ユーザー情報更新](#update_user)
  * [ユーザーのタグ選択](#select_tags_user)
  * [ユーザー詳細を取得](#details_user)
  * [ユーザー削除](#delete_user)
  * [ログアウト](#logout)
* [チケット関連](#ticket)
  * [チケット発行](#create_ticket)
  * [チケット一覧を取得](#get_tickets)
  * [チケット詳細を取得](#details_ticket)
  * [チケットの購入申請一覧を取得](#apply_list_ticket)
  * [チケット更新](#update_ticket)
  * [チケットを既読化](#read_ticket)
  * [チケット購入申請](#apply_ticket)
  * [チケット購入決定](#select_teacher_ticket)
  * [チケットお気に入り](#stock_ticket)
  * [チケットお気に入り解除](#unstock_ticket)
  * [チケット削除](#delete_ticket)
* [タグ関連](#tag)
  * [カテゴリー一覧を取得](#get_categories)
  * [タグ一覧を取得](#get_tags)
* [レビュー関連](#review)
  * [レビューを投稿](#create_review)
  * [レビュー一覧を取得](#get_reviews)

## <a name="user"> ユーザー関連
### <a name="register_user"> ユーザー登録
**エンドポイント**

210.140.71.3/users.json (POST)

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
"http://210.140.71.3/users.json"
```

[目次へ](#mokuji)

---

### <a name="login"> ログイン
(認証トークン発行)

**エンドポイント**

210.140.71.3/login.json (POST)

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
|review_ave|float|評価の平均値|
|teached_num|int|教えた数|
|learned_num|int|学んだ数|
|stock_num|int|お気に入りしている数|
|tags|Array|タグの配列|
|tags/id|int|タグID|
|tags/name|string|タグの名前|
|tags/category_id|int|タグのカテゴリーID|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"user":{"email":"hoge@gmail.com","password":"hogehoge"}}' \
"http://210.140.71.3/login.json"
```

[目次へ](#mokuji)

---

### <a name="update_user"> ユーザー情報更新

**エンドポイント**

210.140.71.3/users/【ユーザーID】.json (PATCH or PUT or POST)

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
|review_ave|float|評価の平均値|
|teached_num|int|教えた数|
|learned_num|int|学んだ数|
|stock_num|int|お気に入りしている数|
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
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP","username":"hoge"}}' \
"http://210.140.71.3/users/1.json"
```

[目次へ](#mokuji)

---

### <a name="select_tags_user"> ユーザーのタグ選択

**エンドポイント**

210.140.71.3/users/【ユーザーID】/select_tags.json (POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|
|user/tags|Array|o|-|[1,2,3,4,5]|選択したタグIDの配列|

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
|review_ave|float|評価の平均値|
|teached_num|int|教えた数|
|learned_num|int|学んだ数|
|stock_num|int|お気に入りしている数|
|tags|Array|タグの配列|
|tags/id|int|タグID|
|tags/name|string|タグの名前|
|tags/category_id|int|タグのカテゴリーID|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP","tags":[1,2,3,4,5]}}' \
"http://210.140.71.3/users/1/select_tags.json"
```

[目次へ](#mokuji)

---

### <a name="details_user"> ユーザー詳細を取得
※認証必要なし(誰でも見られる)

**エンドポイント**

210.140.71.3/users/【ユーザーID】.json (GET)

**リクエストパラメータ**

なし

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|id|int|ユーザーID|
|email|string|メールアドレス|
|username|string|ユーザーネーム|
|last_name|string|名前（姓）|
|first_name|string|名前（名）|
|sex|int|性別（0: 男, 1: 女）|
|introduction|string|自己紹介|
|profile_img_url|string|プロフィール画像のURL|
|header_img_url|string|ヘッダー画像のURL|
|review_ave|float|評価の平均値|
|teached_num|int|教えた数|
|learned_num|int|学んだ数|
|stock_num|int|お気に入りしている数|
|tags|Array|タグの配列|
|tags/id|int|タグID|
|tags/name|string|タグの名前|
|tags/category_id|int|タグのカテゴリーID|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
"http://210.140.71.3/users/1.json"
```
ブラウザで見る場合 : http://210.140.71.3/users/1.json

[目次へ](#mokuji)

---

### <a name="delete_user"> ユーザー削除

**エンドポイント**

210.140.71.3/users/【ユーザーID】.json (DELETE)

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
"http://210.140.71.3/users/1.json"
```

[目次へ](#mokuji)

---

### <a name="logout"> ログアウト
(認証トークン破棄)

**エンドポイント**

210.140.71.3/logout.json (DELETE)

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
"http://210.140.71.3/logout.json"
```

[目次へ](#mokuji)

---

## <a name="ticket"> チケット関連
### <a name="create_ticket"> チケット発行

**エンドポイント**

210.140.71.3/tickets.json (POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|
|ticket/title|string|o|-|test|タイトル|
|ticket/body|string|o|-|hoge|説明|
|ticket/time|float|o|-|2.0|時間|
|ticket/price|int|o|-|2000|金額|
|ticket/skype|boolean|o|-|true|場所（Skype）|
|ticket/hangouts|boolean|o|-|false|場所（Hangouts）|
|ticket/offline_place|string|x|-|shinjuku|場所（オフライン）|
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
|skype|boolean|場所（Skype）|
|hangouts|boolean|場所（Hangouts）|
|offline_place|string|場所（オフライン）|
|beginner|boolean|初心者かどうか|
|header_img_url|string|チケットのヘッダー画像URL|
|ticket_img_url|string|チケットの画像URL|
|bought_user_id|int|チケットを買ったユーザーのID|
|stocked_num|int|お気に入りされている数|
|applied_num|int|購入申請の数|
|created_at|string|作成日時|
|updated_at|string|更新日時|
|user/id|int|ユーザーID|
|user/username|string|ユーザーネーム|
|user/review_ave|float|ユーザーの評価の平均値|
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
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"},"ticket":{"title":"test","body":"hoge","time":2.0,"price":2000,"skype":true,"hangouts":false,"offline_place":"shinjuku","beginner":true,"tags":[1,2,3]}}' \
"http://210.140.71.3/tickets.json"
```

[目次へ](#mokuji)

---

### <a name="get_tickets"> チケット一覧を取得
※認証必要なし(誰でも見られる)

**エンドポイント**

210.140.71.3/tickets.json (GET)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|sort|string|x|_create_|_price_|ソート条件(_create_, _time_, _price_, _popular_,_noticed_)|
|order|string|x|d|a|ソート順(a:昇順, d:降順)|
|limit|int|x|10|5|取得する件数の上限|
|offset|int|x|0|10|取得開始位置(10の時は11個目から取得)|
|user_id|int|△(filterの値による)|-|1|ユーザーID|
|filter|string|x|_all_|_learned_|フィルタリング(_all_, _no_bought_, _teached_, _learned_, _stock_, _matching_)|
|sex|int|x|-|1|性別で絞り込み(指定なし: 全て, 0: 男, 1: 女)|
|place|string|x|-|_online_|場所で絞り込み(指定なし: 全て, _online_: オンライン, _offline_: オフライン)|
|beginner|int|x|-|1|スキルで絞り込み(指定なし: 全て, 0: 初心者以外, 1: 初心者のみ)|
|tag_id|int|x|-|1|タグIDで絞り込み|
|q|string|x|-|ギター|クエリーで検索|

* ソート条件(sort)について
  * デフォルトは新着順（_create_の降順）
  * ただし、filterが_stock_の時のデフォルトはストック降順（最近ストックされたチケットから並ぶ）
  * _popular_の時はお気に入りされている数が多い順に並ぶ（「**人気順**」・orderの指定は無視される）
  * _noticed_の時は購入申請の数が多い順に並ぶ（「**注目のチケット**」・orderの指定は無視される）
  * _create_以外を指定した場合、指定条件が同じ値のものは新着順にソート
* user_idについて
  * filterが_no_bought_の時に含まれていると、指定したユーザーが発行したチケットのみに絞られる
  * 含まれていない場合は、全てのユーザーの発行したチケット一覧となる
    * （ログインしていれば、自分のチケットは購入しないので除いた方が良い？）
  * filterが_teached_,_learned_,_stock_,_matching_の時は、必須パラメータとなる
    * 例(_teached_)：user_idのユーザーが「教えた」チケット一覧
* フィルタリング(filter)について
  * デフォルトは_all_（「全ての」チケット一覧）
  * _no_bought_は「まだ購入されていない」チケット一覧
  * 下記のフィルタリングには**user_idが必要**
    * _teached_（「教えた」チケット一覧）
    * _learned_（「学んだ」チケット一覧）
    * _stock_（「お気に入り」チケット一覧）
      * 「お気に入り」しているチケットが購入された場合は、一覧から消える（購入済みとかを表示するほうが良い？）
    * _matching_（「マッチングした」チケット一覧）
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
|tickets/skype|boolean|場所（Skype）|
|tickets/hangouts|boolean|場所（Hangouts）|
|tickets/offline_place|string|場所（オフライン）|
|tickets/beginner|boolean|初心者かどうか|
|tickets/header_img_url|string|チケットのヘッダー画像URL|
|tickets/ticket_img_url|string|チケットの画像URL|
|tickets/bought_user_id|int|チケットを買ったユーザーのID|
|tickets/stocked_num|int|お気に入りされている数|
|tickets/applied_num|int|購入申請の数|
|tickets/read_flag|boolean|既読済みか**（filter=_matching_の時のみ）**|
|tickets/created_at|string|作成日時|
|tickets/updated_at|string|更新日時|
|tickets/user/id|int|ユーザーID|
|tickets/user/username|string|ユーザーネーム|
|tickets/user/review_ave|float|ユーザーの評価の平均値|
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
"http://210.140.71.3/tickets.json"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&offset=10

**リクエスト例（指定したユーザーが発行した「まだ購入されていない」チケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"user_id":1,"filter":"no_bought"}' \
"http://210.140.71.3/tickets.json"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&user_id=1&filter=no_bought

**リクエスト例（指定したユーザーが「学んだ」チケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"user_id":1,"filter":"learned"}' \
"http://210.140.71.3/tickets.json"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&user_id=1&filter=learned

**リクエスト例（指定したユーザーが「お気に入り」しているチケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"limit":5,"user_id":1,"filter":"stock"}' \
"http://210.140.71.3/tickets.json"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?limit=5&user_id=1&filter=stock

**リクエスト例（「ギター」というキーワードが含まれている「まだ購入されていない」チケット一覧）**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"filter":"no_bought","q":"ギター"}' \
"http://210.140.71.3/tickets.json"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&filter=no_bought&q=ギター

[目次へ](#mokuji)

---

### <a name="details_ticket"> チケット詳細を取得
※認証必要なし(誰でも見られる)

**エンドポイント**

210.140.71.3/tickets/【チケットID】.json (GET)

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
|skype|boolean|場所（Skype）|
|hangouts|boolean|場所（Hangouts）|
|offline_place|string|場所（オフライン）|
|beginner|boolean|初心者かどうか|
|header_img_url|string|チケットのヘッダー画像URL|
|ticket_img_url|string|チケットの画像URL|
|bought_user_id|int|チケットを買ったユーザーのID|
|stocked_num|int|お気に入りされている数|
|applied_num|int|購入申請の数|
|created_at|string|作成日時|
|updated_at|string|更新日時|
|user/id|int|ユーザーID|
|user/username|string|ユーザーネーム|
|user/review_ave|float|ユーザーの評価の平均値|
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
"http://210.140.71.3/tickets/1.json"
```
ブラウザで見る場合 : http://210.140.71.3/tickets/1.json

[目次へ](#mokuji)

---

### <a name="apply_list_ticket"> チケットの購入申請一覧を取得
※認証必要なし(誰でも見られる)

**エンドポイント**

210.140.71.3/tickets/【チケットID】/apply.json (GET)

**リクエストパラメータ**

なし

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|apply_list|Array|購入申請の配列|
|apply_list/id|int|購入申請ID|
|apply_list/comment|string|一言コメント|
|apply_list/ticket_id|int|チケットID|
|apply_list/created_at|string|作成日時|
|apply_list/user/id|int|ユーザーID|
|apply_list/user/last_name|string|ユーザーの名前（姓）|
|apply_list/user/first_name|string|ユーザーの名前（名）|
|apply_list/user/review_ave|float|ユーザーの評価の平均値|
|apply_list/user/profile_img_url|string|ユーザーのプロフィール画像URL|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
"http://210.140.71.3/tickets/34/apply.json"
```
ブラウザで見る場合 : http://210.140.71.3/tickets/34/apply.json

[目次へ](#mokuji)

---

### <a name="update_ticket"> チケット更新

**エンドポイント**

210.140.71.3/tickets/【チケットID】.json (PATCH or PUT or POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|
|ticket/title|string|△|-|updatetest|タイトル|
|ticket/body|string|△|-|updatehoge|説明|
|ticket/time|float|△|-|2.5|時間|
|ticket/price|int|△|-|2500|金額|
|ticket/skype|boolean|△|-|true|場所（Skype）|
|ticket/hangouts|boolean|△|-|false|場所（Hangouts）|
|ticket/offline_place|string|△|-|shinjuku|場所（オフライン）|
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
|skype|boolean|場所（Skype）|
|hangouts|boolean|場所（Hangouts）|
|offline_place|string|場所（オフライン）|
|beginner|boolean|初心者かどうか|
|header_img_url|string|チケットのヘッダー画像URL|
|ticket_img_url|string|チケットの画像URL|
|bought_user_id|int|チケットを買ったユーザーのID|
|stocked_num|int|お気に入りされている数|
|applied_num|int|購入申請の数|
|created_at|string|作成日時|
|updated_at|string|更新日時|
|user/id|int|ユーザーID|
|user/username|string|ユーザーネーム|
|user/review_ave|float|ユーザーの評価の平均値|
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
"http://210.140.71.3/tickets/1.json"
```

[目次へ](#mokuji)

---

### <a name="read_ticket"> チケット既読化
※マッチングしたチケットを既読化する

**エンドポイント**

210.140.71.3/tickets/【チケットID】/read.json (PATCH or PUT or POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|message|string|成功した場合は「Ticket was successfully read.」|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X PATCH \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"}}' \
"http://210.140.71.3/tickets/6/read.json"
```

[目次へ](#mokuji)

---

### <a name="apply_ticket"> チケット購入申請

**エンドポイント**

210.140.71.3/tickets/【チケットID】/apply.json (POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|
|comment|string|x|-|I will teach it!|一言コメント|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|message|string|成功した場合は「Ticket was successfully applied.」|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"},"comment":"I will teach it!"}' \
"http://210.140.71.3/tickets/6/apply.json"
```

[目次へ](#mokuji)

---

### <a name="select_teacher_ticket"> チケット購入決定
※チケットを購入してもらう先生を決定する

**エンドポイント**

210.140.71.3/tickets/【チケットID】/select_teacher.json (PATCH or PUT or POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|
|teacher_id|int|o|-|2|先生のユーザーID|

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
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"},"teacher_id":2}' \
"http://210.140.71.3/tickets/1/select_teacher.json"
```

[目次へ](#mokuji)

---

### <a name="stock_ticket"> チケットお気に入り

**エンドポイント**

210.140.71.3/tickets/【チケットID】/stock.json (POST)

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
"http://210.140.71.3/tickets/6/stock.json"
```

[目次へ](#mokuji)

---

### <a name="unstock_ticket"> チケットお気に入り解除

**エンドポイント**

210.140.71.3/tickets/【チケットID】/stock.json (DELETE)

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
"http://210.140.71.3/tickets/6/stock.json"
```

[目次へ](#mokuji)

---

### <a name="delete_ticket"> チケット削除

**エンドポイント**

210.140.71.3/tickets/【チケットID】.json (DELETE)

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
"http://210.140.71.3/tickets/1.json"
```

[目次へ](#mokuji)

---

## <a name="tag"> タグ関連
### <a name="get_categories"> カテゴリー一覧を取得
※認証必要なし(誰でも見られる)

**エンドポイント**

210.140.71.3/categories.json (GET)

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
"http://210.140.71.3/categories.json"
```

ブラウザで見る場合 : http://210.140.71.3/categories.json

[目次へ](#mokuji)

---

### <a name="get_tags"> タグ一覧を取得
※認証必要なし(誰でも見られる)

**エンドポイント**

210.140.71.3/tags.json (GET)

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
"http://210.140.71.3/tags.json"
```

ブラウザで見る場合 : http://210.140.71.3/tags.json?category_id=1

[目次へ](#mokuji)

---

## <a name="review"> レビュー関連
### <a name="create_review"> レビュー投稿

**エンドポイント**

210.140.71.3/rebiews.json (POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|
|review/score|int|o|-|4|スコア|
|review/comment|string|x|-|arigato|コメント|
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
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"},"review":{"score":4,"comment":"arigato"},"ticket_id":6}' \
"http://210.140.71.3/reviews.json"
```

[目次へ](#mokuji)

---

### <a name="get_reviews"> レビュー一覧を取得
※認証必要なし(誰でも見られる)

**エンドポイント**

210.140.71.3/reviews.json (GET)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user_id|int|○|-|1|ユーザーID|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|reviews|Array|レビューの配列|
|reviews/id|int|レビューID|
|reviews/score|int|スコア|
|reviews/comment|string|コメント|
|reviews/created_at|string|投稿日時|
|reviews/ticket/id|int|チケットID|
|reviews/ticket/title|string|チケットのタイトル|
|reviews/from_user/id|int|評価したユーザーID|
|reviews/from_user/username|string|評価したユーザーネーム|
|reviews/from_user/username|string|評価したユーザーのプロフィール画像URL|
|reviews/to_user/id|int|評価されたユーザーID|
|reviews/to_user/username|string|評価されたユーザーネーム|
|reviews/from_user/username|string|評価されたユーザーのプロフィール画像URL|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"user_id":1}' \
"http://210.140.71.3/reviews.json"
```
ブラウザで見る場合 : http://210.140.71.3/reviews.json?user_id=1

[目次へ](#mokuji)

---