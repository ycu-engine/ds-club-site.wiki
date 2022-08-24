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