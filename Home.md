# Web Apiドキュメント
## データ形式
APIとのデータの送受信にはJSONを利用します。

## エラーレスポンス
エラーが発生した場合、エラーを表現するオブジェクトを含んだエラーレスポンスが返却されます。

このオブジェクトには、エラーの内容を説明するmessageプロパティが含まれます。

```
{
  "message": "token invalid"
}
```

## 認証認可
### アクセストークン
アクセストークンは、以下のようにAuthorizationリクエストヘッダに含める必要があります。
```
Authorization: Bearer 1234567890abcdef
```
アクセストークンの取得方法は後述のアクセストークンAPIを参照して下さい。

## APIエンドポイント
- [アクセストークンAPI](https://github.com/kuranari/mblog/wiki/アクセストークンAPI)
- [記事API](https://github.com/kuranari/mblog/wiki/記事API)
- [お気に入りAPI](https://github.com/kuranari/mblog/wiki/お気に入りAPI)