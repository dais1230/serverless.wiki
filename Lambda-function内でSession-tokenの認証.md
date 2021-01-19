Shopify appでのSession tokenの認証では、以下のURLにある通り、JWTを取得し、検証するという方式で行います。
https://shopify.dev/tutorials/authenticate-your-app-using-session-tokens

## 認証フロー
<img width="798" alt="スクリーンショット 2020-12-01 13 55 29" src="https://user-images.githubusercontent.com/21375060/100698889-ec95e400-33dc-11eb-936e-b1ba8d82a0e3.png">

画像にあるように、FrontendでApp Bridge Clientを作成し、App Bridgeを使ってJWT Tokenを取得、それをBackend(今回はLambda使用）に投げ、Backend内で検証した結果正しいUserと判断できた場合、Dataを返すという流れです。

Backendで検証するのは3つです。
- 正しいsignatureかどうか
- tokenが失効していないかどうか
- shopが存在するかどうか


## 1. Setup (Frontend)
1.1 App Bridge appを定義します。
```
import createApp from '@shopify/app-bridge';

const app = createApp({
  apiKey: process.env.REACT_APP_SHOPIFY_API_KEY,
  shopOrigin: process.env.REACT_APP_SHOP_ORIGIN
})
```
1.2 Apollo Clientを定義し、Apollo Providerに渡します。（このとき、app-bridge-utilsからauthenticatedFetchをimportします。）
```
import { authenticatedFetch } from '@shopify/app-bridge-utils';

const client = new ApolloClient({
  link: new HttpLink({
    credentials: 'same-origin',
    fetch: authenticatedFetch(app)
  }),
  cache: new InMemoryCache()
});

ReactDOM.render(
  <ApolloProvider client={client}>
    <App />
  </ApolloProvider>,
  document.getElementById('root')
);
```
これでSetupは完了です。


## 2. Actionの作成

#### 2.1. session tokenを取得し、storeに保存するためのactionを記述
以下のようにapp bridgeのgetSessionTokenのmethodを使って、非同期でsession tokenを取得し、storeに保存するためのactionを記述します。
```
import { getSessionToken } from '@shopify/app-bridge-utils';
~~~~~
~~~~~
export function setSessionToken() {
  return async dispatch => {
    dispatch(saveSessionTokenPending())
    await getSessionToken(app)
    .then(res => {
      dispatch(saveSessionTokenSuccess(res))
    })
    .catch(err => {
      dispatch(saveSessionTokenError(err))
    })
  }
}
```

#### 2.2. session tokenのvalidationを行うlambda functionをcallするactionを記述
Session TokenをBackendに渡し、検証する処理を書いていきます。ここで、apiKey、apiSecret、shopNameは全て必要になるので、.envに設定してください。
4で記述しますが、lambda function内でsessionのstatusを確認し、フロントエンドへ返します。問題がなければproductsを呼び、expiredの場合は再度2.1で設定したsetSessionTokenをcallします。errorの場合はerror pageを表示するようにします。
```
export function validateSessionToken(accessToken, sessionToken, products = false) {
  return async dispatch => {
    const authorizationHeader = `Bearer ${sessionToken}`
    const apiKey = process.env.REACT_APP_SHOPIFY_API_KEY
    const apiSecret = process.env.REACT_APP_SHOPIFY_API_SECRET
    const shopName = process.env.REACT_APP_SHOP_ORIGIN
    const axios = axiosBase.create({
      baseURL: process.env.REACT_APP_VALIDATE_SESSION_TOKEN_ENDPOINT,
      headers: {
        'Content-Type': 'application/json',
        "Authorization": authorizationHeader
      },
      responseType: 'json'
    })
    await axios.get(`/?apiKey=${apiKey}&apiSecret=${apiSecret}&shopName=${shopName}`)
                .then(res => {
                  if (res.data === 'valid' && products) {
                    dispatch(fetchProducts(accessToken))
                  }
                  if (res.data === 'expired') {
                    dispatch(setSessionToken())
                  }
                })
                .catch(err => {
                  history.push('/error')
                })
  }
```

#### 2.3. storeに保存されたsession tokenの変更を監視し、updateされたら、再度validationSessionTokenを呼ぶようにする
```

// watch session token update
let w = watch(store.getState, 'sessionReducer.sessionToken')
store.subscribe(w((newVal, oldVal) => {
  if (newVal !== oldVal && oldVal) {
    const accessToken = store.getState().authReducer.accessToken
    store.dispatch(validateSessionToken(accessToken, newVal, true))
  }
}))
```
これでsessionが切れたら、自動的にsessionを再取得し、再度検証、必要があればproductsをfetchするフローができました。

## 3. Lambda Functionの作成
[Serverless Frameworkの使い方](https://github.com/fujinaga4fracta/sandbox-spa/wiki/Serverless-Framework%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)で書いた通り、lambda function用のfileを作成し、serverless.yml内で定義した後、deployすることでlambdaに反映されます。
deployまで完了したら、[1. Lambdaの環境構築について](https://github.com/fujinaga4fracta/sandbox-spa/wiki/1.-Lambda%E3%81%AE%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)を参考に、API Gatewayまで作成してください。


## 4. Lambda Function内でSession Tokenの検証
まず、Session Tokenをheaderで渡すことができたら、jwtをdecodeするlibrary等を使ってtokenをdecodeします。
decodeした結果、以下のようなvalueが取得できます。
```
{
  "iss": "shop admin domainのurl",
  "dest": "shop domainのurl",
  "aud": "api key",
  "sub": "user id",
  "exp": "tokenの失効日時",
  "nbf": "tokenをアクティベートした日時",
  "iat": "tokenの発行日時",
  "jti": "安全でランダムなUUID",
  "sid": "session ID"
}
```
以上のvalueを使い、失効していないかの検証、queryStringで渡したapiKey、apiSecret、shopNameと比較、検証します。
```
const jwt_decode = require('jwt-decode');

module.exports.validateSessionToken = async (event, context, callback) => {
  let status = null
  if (!event) {
    return
  }
  if (event.headers.Authorization) {
    const decoded = jwt_decode(event.headers.Authorization.split(' ')[1])
    if (Date.now() >= decoded.exp * 1000) {
      status = 'expired'
    }
    if (Date.now() <= decoded.nbf * 1000) {
      status = 'expired'
    }
    if (decoded.dest !== `https://${event["queryStringParameters"]["shopName"]}`) {
      return
    }
    if (decoded.aud !== event["queryStringParameters"]["apiKey"]) {
      return
    }

    const verified = isVerified(event.headers.Authorization, event["queryStringParameters"]["apiSecret"])
    if (!verified && status !== 'expired') {
      return
    }
  }
~~~~~
~~~~~
}
```
続いて、shopが存在しているかの確認をします。最初にアプリをインストールされた時点で、DBにshopが保存されているはずなので、queryStringでfrontendから渡したshopNameがDynamoDBに保存されているshopNameと一致するかを検証します。

```
const AWS = require('aws-sdk');
// Set the region and create the DynamoDB service object
AWS.config.update({region: 'ap-northeast-1'});
const ddb = new AWS.DynamoDB({apiVersion: '2012-08-10'});

module.exports.validateSessionToken = async (event, context, callback) => {
~~~~~
~~~~~
  if (status !== 'expired') {
    const params = {
      TableName: 'Shop',
      Key: {
        shopName: {
          S: event["queryStringParameters"]["shopName"]
        }
      }
    }

    let res = {}

    await ddb.getItem(params, function(err, data) {
      if (err) {
        console.log("err", err);
      } else {
        res = data
      }
    }).promise();

    if (Object.keys(res).length !== 0) {
      status = 'valid'
    }
  }
~~~~~
~~~~~
}
```
この全ての検証でsession tokenがsecureであることが確認されたら、初めてDBやshopifyからdataを取得し、frontendに返すことができます。
