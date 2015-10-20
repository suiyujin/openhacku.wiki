## ユーザー周り
### ユーザー登録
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
|authentication_token|string|認証トークン(ユーザー登録時はnullが返る)|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"user":{"email":"hoge@gmail.com","password":"hogehoge","password_confirmation":"hogehoge"}}' \
"http://210.140.71.3/users"
```

### ログイン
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

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"user":{"email":"hoge@gmail.com","password":"hogehoge"}}' \
"http://210.140.71.3/login"
```

### ログアウト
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

## チケット周り
### チケット発行

**エンドポイント**

210.140.71.3/ticket (POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|user/token|text|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|
|title|string|o|-|hoge@gmail.com|メールアドレス|
|body|text|o|-|5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP|ログイン時に取得した認証トークン|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|message|string|成功した場合は「logout successful.」|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"user":{"token":"5jqnwsTAZ6x9gN9J1yEACaYppQyprSPP"},"ticket":{"title":"test","body":"hoge","time":2.0,"price":2000,"place":"shinjuku"}}' "http://localhost:3000/tickets"
```