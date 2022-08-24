## 概要

詳細については[swagger ui](https://biwacode.abelab.dev/swagger-ui/index.html)を確認してください。

## 顧客向けAPI

<details>
<summary>認証</summary>

#### ログインAPI

```
POST
/api/login
```

#### ログアウトAPI

```
POST
/api/logout
```

</details>

<details>
<summary>メニュー</summary>

#### メニューリスト取得API

```
GET
/api/shops/{shop_id}/menus
```

</details>

<details>
<summary>注文</summary>

#### 注文作成API

```
POST
/api/shops/{shop_id}/orders
```

</details>

<details>
<summary>取引</summary>

#### ログイン取引取得API

```
GET
/api/transactions/me
```

</details>

## 店舗向けAPI

<details>
<summary>認証</summary>

#### ログインAPI

```
POST
/api/admin/login

{
  code: 店舗コード（String）,
  password: パスワード(String),
}
```

#### ログアウトAPI

```
POST
/api/admin/logout
```

</details>

<details>
<summary>メニュー</summary>

#### メニューリスト取得API

```
GET
/api/admin/shops/{shop_id}/menus
```

#### メニュー作成API

```
POST
/api/admin/shops/{shop_id}/menus
```

#### メニュー削除API

```
DELETE
/api/admin/shops/{shop_id}/menus/{menu_id}
```

</details>

<details>
<summary>注文</summary>

#### 注文ステータス変更API

```
PUT
/api/admin/shops/{shop_id}/orders/{order_id}/menus/{menu_id}
```

</details>

<details>
<summary>取引</summary>

#### 取引一覧取得API

```
GET
/api/admin/shops/{shop_id}/transactions
```

#### 取引取得API

```
GET
/api/admin/shops/{shop_id}/transactions/{transaction_id}
```

#### 取引削除API

```
DELETE
/api/admin/shops/{shop_id}/transactions/{transaction_id}
```

</details>