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
<summary>ユーザ</summary>

#### プロフィール取得API

```
GET
/api/users/me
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