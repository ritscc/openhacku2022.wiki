## 顧客向けAPI

### ◇ 認証

<details>
<summary>ログインAPI</summary>

```
POST
/api/login
```

</details>

<details>
<summary>ログアウトAPI</summary>

```
POST
/api/logout
```

</details>

### ◇ ユーザ

<details>
<summary>ログインユーザプロフィールAPI</summary>

```
POST
/api/users/me
```

</details>

### ◇ メニュー

<details>
<summary>メニューリスト取得API</summary>

```
GET
/api/shops/{shop_id}/menus
```

</details>

<details>
<summary>メニュー取得API</summary>

```
GET
/api/shops/{shop_id}/menus/{menu_id}
```

</details>

## 店舗向けAPI

### ◇ 認証

<details>
<summary>ログインAPI</summary>

```
POST
/api/admin/login

{
  code: String,
  password: String,
}
```

</details>

<details>
<summary>ログアウトAPI</summary>

```
POST
/api/admin/logout
```

</details>

---

<details>
<summary>ユーザ</summary>

```
POST
/api/admin/logout
```

</details>