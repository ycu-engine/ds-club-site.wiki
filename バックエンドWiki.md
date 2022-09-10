# バックエンドがよくわからんってなったときにみるWiki
そもそもバックエンドってなんだって人→[[バックエンドとは｜「分かりそう」で「分からない」でも「分かった」気になれるIT用語辞典]](https://wa3.i-3-i.info/word18738.html)

自分用に適当に作っているだけなので間違っていたら修正してください。

## 構成要素
* [Firebase](#Firebase)
* [GraphQL](#GraphQL)

## Firebase
FirebaseとはGoogleが提供している**モバイル・Webアプリケーション向けのプラットフォーム**です。

一部制限があるものもありますが、無料プランで使用することもできます。

さまざまな機能が用意されていますが、本プロジェクトで使用されているものは以下の3つです。

### 1. Cloud Firestore
→SQLを使わないNoSQLのデータベース

参考: [【図で解説】Firestoreでできること・できないこと - Zenn](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwjuk_znl9_5AhX3m1YBHXvNCEIQFnoECCMQAQ&url=https%3A%2F%2Fzenn.dev%2Fyucatio%2Farticles%2F173f386c471398&usg=AOvVaw3MzVw3ml2ghQe-MwkzYtAl)

### 2. Cloud Storage for Firebase
→Cloud Storage for Firebaseはユーザーが作成した写真やビデオなどのコンテンツを保存するサービス


### 3. Firebase Authentication
→認証機能を提供してくれるサービス

参考: [Firebase Authenticationってどんなもの？利用するメリット](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwjWqIj6mN_5AhUAxIsBHRdIDJoQFnoECBIQAQ&url=https%3A%2F%2Fgiginc.co.jp%2Fblog%2Fgiglab%2FFirebase_Authentication&usg=AOvVaw155lW3VGI6BqcJxKyS7WO2&cshid=1661334522662350)

### 利用方法
```ts
// backend/src/clients/firebase/index.ts
import { initializeApp } from 'firebase-admin/app'
import { getFirestore } from 'firebase-admin/firestore'
import { getStorage } from 'firebase-admin/storage'
import { getAuth } from 'firebase-admin/auth'

const app = initializeApp()

export const firestore = getFirestore(app)
export const storage = getStorage(app)
export const auth = getAuth(app)
```
上記のコードで`export`されたものを`import`して色々使っていく。

---

## GraphQL
APIのための問い合わせ言語
詳細はググってみてください
本項は[初めてのGraphQL - O'Reilly](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwil5deN44n6AhUEgpQKHXq1BHQQFnoECAYQAQ&url=https%3A%2F%2Fwww.oreilly.co.jp%2Fbooks%2F9784873118932%2F&usg=AOvVaw1Zn_BYGAvX1qgWYUql3oEw)を参考に作成しています

### スキーマ
**データ型の集合**のこと。本プロジェクトでは`services/backend/schema.graphql`がスキーマファイルに該当する

### 型
型は以下のように定義します
```graphql
type User {
  id: ID!
  name: String!
  post: [Post]!
}
```

この場合、User型はidとnameとpostのフィールドを持ちます。また、それぞれID型、String型,Post型を取ります。

また、postフィールドには！（エクスクラメーションマーク）が付いていないので、null(空っぽ)の可能性があります。
例えばTwitterのアカウントで考えると、IDや、名前は全てのアカウントが持ちますが、投稿があるとは限りません。

### 組み込みの型（スカラー型）
GraphQLにはいくつか組み込みで型が定義されています。組み込みの型は**スカラー型**と呼ばれます。
* Int
* Float
* String
* Boolean
* ID

### カスタムスカラー型
先に説明したスカラー型以外にも自分でカスタムスカラーを使うことができます
例を示します

```graphql
scalar DataTime

type Post {
  id: ID!
  text: String!
  createdAt: DataTime!
}
```

このようにすれば定義できます。
注目してほしいのはスカラー型はオブジェクト型と違い**フィールドを持たない**という点です。

### Enum(列挙型)
あらかじめ定められた特定の文字列の1つを返すスカラー型のことをEnumといいます。

```graphql
enum Role {
  MASTER
  BIGINNER
}
```