## <a name="mokuji"> 目次
* [ユーザー関連](#user)
  * [ユーザー登録](#register_user)
  * [ログイン](#login)
  * [ログアウト](#logout)
* [チケット関連](#ticket)
  * [チケット発行](#create_ticket)
  * [(全ての)チケット一覧を取得](#get_tickets)
  * [(自分の発行した)チケット一覧を取得](#my_tickets)
  * [チケット詳細を取得](#details_ticket)
  * [チケット更新](#update_ticket)
  * [チケット購入](#buy_ticket)
  * [チケット削除](#delete_ticket)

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
|user/name|string|o|-|hoge|名前|
|user/introduction|string|x|-|Hello! hogehogehoge.|自己紹介|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|id|int|ユーザーID|
|email|string|メールアドレス|
|name|string|名前|
|introduction|string|自己紹介|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"user":{"email":"hoge@gmail.com","password":"hogehoge","password_confirmation":"hogehoge","name":"hoge","introduction":"Hello! hogehogehoge."}}' \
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
|name|string|名前|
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
|ticket/sex|int|o|-|0|希望する性別(0:どちらでも良い, 1:男, 2:女)|
|ticket/review_min|float|o|-|2.5|評価の最低値(範囲:0.0〜5.0)|
|ticket/level|int|o|-|1|難易度(0:初級, 1:中級, 2:上級)|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|id|string|チケットID|
|title|string|タイトル|
|body|string|説明|
|time|float|時間|
|price|int|金額|
|place|string|場所|
|sex|int|希望する性別(0:どちらでも良い, 1:男, 2:女)|
|review_min|float|評価の最低値(範囲:0.0〜5.0)|
|level|int|難易度(0:初級, 1:中級, 2:上級)|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"},"ticket":{"title":"test","body":"hoge","time":2.0,"price":2000,"place":"shinjuku","sex":0,"review_min":2.5,"level":1}}' \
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
|sort|string|x|create|price|ソート条件(create, time, price, review_min, level)|
|order|string|x|d|a|ソート順(a:昇順, b:降順)|
|limit|int|x|10|5|取得する件数制限|
|offset|int|x|0|10|取得開始位置(10の時は11個目から取得)|
|user_id|int|△|-|1|ユーザーID()|
|filter|string|x|all|learned|フィルタリング(all, no_bought, teached, learned)|

* ソート条件について
  * デフォルトは新着順(createの降順)
  * create以外を指定した場合、指定条件が同じ値のものは新着順にソート
* user_idについて
  * リクエストに含めると、指定したユーザーのチケットのみに絞られる
  * 指定したユーザーのチケット一覧となる
  * 含めない場合は、全てのユーザーのチケット一覧となる
  * filterパラメータがteachedまたはlearnedの時は必須パラメータとなる
* フィルタリングについて
  * デフォルトは「全ての」チケット一覧(all)
  * no_boughtは「まだ購入されていない」チケット一覧
  * teached(「教えた」チケット一覧)とlearned(「学んだ」チケット一覧)はuser_idが必要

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
|tickets/sex|int|希望する性別(0:どちらでも良い, 1:男, 2:女)|
|tickets/review_min|float|評価の最低値(範囲:0.0〜5.0)|
|tickets/level|int|難易度(0:初級, 1:中級, 2:上級)|
|tickets/user/id|int|ユーザーID|
|tickets/user/name|string|ユーザーの名前|
|tickets/user/profile_img_url|string|ユーザーのプロフィール画像URL|

**リクエスト例(全てのユーザーの「全ての」チケット一覧)**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"offset":10}' \
"http://210.140.71.3/tickets"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&offset=10

**リクエスト例(指定したユーザーの「まだ購入されていない」チケット一覧)**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"offset":10,"user_id":1,"filter":"no_bought"}' \
"http://210.140.71.3/tickets"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&offset=10&user_id=1&filter=no_bought

**リクエスト例(指定したユーザーの「学んだ」チケット一覧)**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"sort":"price","order":"a","limit":5,"offset":10,"user_id":1,"filter":"learned"}' \
"http://210.140.71.3/tickets"
```
ブラウザで見る場合 : http://210.140.71.3/tickets.json?sort=price&order=a&limit=5&offset=10&user_id=1&filter=learned

[目次へ](#mokuji)

---

### <a name="my_tickets"> 「自分の発行した」チケット一覧を取得

※購入済みのチケットは含んでいません

**エンドポイント**

210.140.71.3/tickets/my_list (GET)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|string|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|
|sort|string|x|create|price|ソート条件(create, time, price, review_min, level)|
|order|string|x|d|a|ソート順(a:昇順, b:降順)|
|limit|int|x|10|5|取得する件数制限|
|offset|int|x|0|10|取得開始位置(10の時は11個目から取得)|

* ソート条件について
  * デフォルトは新着順(createの降順)
  * create以外を指定した場合、指定条件が同じ値のものは新着順にソート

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
|tickets/sex|int|希望する性別(0:どちらでも良い, 1:男, 2:女)|
|tickets/review_min|float|評価の最低値(範囲:0.0〜5.0)|
|tickets/level|int|難易度(0:初級, 1:中級, 2:上級)|
|tickets/user/id|int|ユーザーID|
|tickets/user/name|string|ユーザーの名前|
|tickets/user/profile_img_url|string|ユーザーのプロフィール画像URL|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"},"sort":"price","order":"a","limit":5,"offset":10}' \
"http://210.140.71.3/tickets/my_list"
```

[目次へ](#mokuji)

---

### <a name="teached_tickets"> 「教えた」チケット一覧を取得
※認証必要なし(誰でも見られる)

**エンドポイント**

210.140.71.3/tickets/teached (GET)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user_id|int|o|-|1|ユーザーID|
|sort|string|x|create|price|ソート条件(create, time, price, review_min, level)|
|order|string|x|d|a|ソート順(a:昇順, b:降順)|
|limit|int|x|10|5|取得する件数制限|
|offset|int|x|0|10|取得開始位置(10の時は11個目から取得)|

* ソート条件について
  * デフォルトは新着順(createの降順)
  * create以外を指定した場合、指定条件が同じ値のものは新着順にソート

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
|tickets/sex|int|希望する性別(0:どちらでも良い, 1:男, 2:女)|
|tickets/review_min|float|評価の最低値(範囲:0.0〜5.0)|
|tickets/level|int|難易度(0:初級, 1:中級, 2:上級)|
|tickets/user/id|int|ユーザーID|
|tickets/user/name|string|ユーザーの名前|
|tickets/user/profile_img_url|string|ユーザーのプロフィール画像URL|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"user_id":1,"sort":"price","order":"a","limit":5}' \
"http://210.140.71.3/tickets/teached"
```

ブラウザで見る場合 : http://210.140.71.3/tickets/teached.json?user_id=1&sort=price&order=a&limit=5

[目次へ](#mokuji)

---

### <a name="learned_tickets"> 「学んだ」チケット一覧を取得
※認証必要なし(誰でも見られる)

**エンドポイント**

210.140.71.3/tickets/learned (GET)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user_id|int|o|-|1|ユーザーID|
|sort|string|x|create|price|ソート条件(create, time, price, review_min, level)|
|order|string|x|d|a|ソート順(a:昇順, b:降順)|
|limit|int|x|10|5|取得する件数制限|
|offset|int|x|0|10|取得開始位置(10の時は11個目から取得)|

* ソート条件について
  * デフォルトは新着順(createの降順)
  * create以外を指定した場合、指定条件が同じ値のものは新着順にソート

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
|tickets/sex|int|希望する性別(0:どちらでも良い, 1:男, 2:女)|
|tickets/review_min|float|評価の最低値(範囲:0.0〜5.0)|
|tickets/level|int|難易度(0:初級, 1:中級, 2:上級)|
|tickets/user/id|int|ユーザーID|
|tickets/user/name|string|ユーザーの名前|
|tickets/user/profile_img_url|string|ユーザーのプロフィール画像URL|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X GET \
-d '{"user_id":1,"sort":"price","order":"a","limit":5}' \
"http://210.140.71.3/tickets/learned"
```

ブラウザで見る場合 : http://210.140.71.3/tickets/learned.json?user_id=1&sort=price&order=a&limit=5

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
|sex|int|希望する性別(0:どちらでも良い, 1:男, 2:女)|
|review_min|float|評価の最低値(範囲:0.0〜5.0)|
|level|int|難易度(0:初級, 1:中級, 2:上級)|
|user/id|int|ユーザーID|
|user/name|string|ユーザーの名前|
|user/profile_img_url|string|ユーザーのプロフィール画像URL|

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
|ticket/sex|int|△|-|0|希望する性別(0:どちらでも良い, 1:男, 2:女)|
|ticket/review_min|float|△|-|2.5|評価の最低値(範囲:0.0〜5.0)|
|ticket/level|int|△|-|1|難易度(0:初級, 1:中級, 2:上級)|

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
|sex|int|希望する性別(0:どちらでも良い, 1:男, 2:女)|
|review_min|float|評価の最低値(範囲:0.0〜5.0)|
|level|int|難易度(0:初級, 1:中級, 2:上級)|
|user/id|int|ユーザーID|
|user/name|string|ユーザーの名前|
|user/profile_img_url|string|ユーザーのプロフィール画像URL|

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