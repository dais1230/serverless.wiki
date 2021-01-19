https://shopify.dev/tutorials/authenticate-with-oauth

## 認証フロー
<img width="729" alt="スクリーンショット 2020-12-01 15 38 47" src="https://user-images.githubusercontent.com/21375060/100706013-90868c00-33eb-11eb-99e6-a45e425b9cce.png">

## 1. promptを表示する
上の画像のフローにあるように、userがアプリをインストールするボタンを押した後、promptを表示させる画面にredirectさせる必要があります。ここでいうpromptというのは、以下のような画面となります。
<img width="753" alt="スクリーンショット 2020-12-01 16 06 31" src="https://user-images.githubusercontent.com/21375060/100708208-41daf100-33ef-11eb-8580-65e3a6a08192.png">

アプリインストールボタンを押した際に飛ばす画面というのは設定画面で設定できるので、`/auth`に飛ばすよう設定します。次に、Auth.jsx（/authで表示する画面）を作成します。
DB内にshopがあるかどうかを確認し、ある場合はtopページに飛ばし、ない場合はauthのフローへ飛ばします。permissionUrlというのが、promptを表示するために必要なものです。各valueについては以下です。
```
{shop}: shop name
{api_key}: shopifyアプリのAPI Key.
{scopes}: 自分がアプリ内で行いたいアクションについてpermissionを付与しています。例） `scope=write_orders,read_customers（注文のcreateもしくはupdate、顧客のreadを許可）
{redirect_uri}: クライアントの認証後に飛ばすurlになります。Partner Dashboardで定義したurlを記述します。ここでは`/callback`とします。
{nonce}: アプリがauthorizationの際にこのvalueをcheckすることで、セキュリティを高めます。そのため、都度ランダムな値が入るようにします。
```
以上のことをふまえて、以下のように`Auth.jsx`を編集します。
```
import React, { useEffect } from 'react';
import { connect } from 'react-redux';
import { Redirect } from '@shopify/app-bridge/actions';
import { v4 as uuidv4 } from 'uuid';
import app from '../appBridge'

import { verifyShop } from '../actions/index';

const Auth = ({ verifyShop }) => {
  const apiKey = process.env.REACT_APP_SHOPIFY_API_KEY;
  const scopes = process.env.REACT_APP_SCOPES;
  const shopOrigin = process.env.REACT_APP_SHOP_ORIGIN;
  const nonce = uuidv4()
  const accessMode = 'offline'
  const redirectUri = process.env.REACT_APP_APPLICATION_URL + '/callback';
  const permissionUrl = `https://${shopOrigin}/admin/oauth/authorize?client_id=${apiKey}&protocol=https://&scope=${scopes}&redirect_uri=${redirectUri}&state=${nonce}&grant_options[]=${accessMode}`;

  useEffect(() => {
    let shopExist = false
    verifyShop(shopOrigin)
      .then(res => {
        shopExist = res
        if (shopExist) {
          window.location.assign(process.env.REACT_APP_APPLICATION_URL);
        } else {
          if (window.top === window.self) {
            window.location.assign(permissionUrl);
          } else {
            Redirect.create(app).dispatch(Redirect.Action.REMOTE, permissionUrl);
          }
        }
      })
      .catch(err => {
        console.log('err', err)
      })
  }, []);

  return (
    <div></div>
  )
}

const mapStateToProps = () => ({})

const mapDispatchToProps = dispatch => ({
  verifyShop: shopOrigin => dispatch(verifyShop(shopOrigin))
})

export default connect(
  mapStateToProps,
  mapDispatchToProps
)(Auth)
```


## 2. Callback先でAccess Token取得後、embedded appに飛ばす
promptでインストールを選択すると、先程設定したcallback先に飛ぶようになっています。今回は`/callback`というurlに飛ぶようにしました。`Callback.jsx`を以下のように編集します。

ここで行っていることは以下の2つです。
- access tokenを取得し、DBにセーブする。
- embeddedされたアプリのurlに飛ばす。

```
import React, { useEffect } from 'react';
import { connect } from 'react-redux';
import { parse } from 'query-string';

import { saveAccessToken } from '../actions/index';

const Callback = (props) => {
  useEffect(() => {
    const query = parse(props.location.search);
    props.saveAccessToken(query)

    const redirectUri = `https://${query.shop}/admin/apps/${process.env.REACT_APP_SHOPIFY_API_KEY}`
    window.location.assign(redirectUri);
  }, [saveAccessToken]);

  return (
    <div>callback</div>
  )
}
const mapStateToProps = state => ({
  accessToken: state.authReducer.accessToken,
  products: state.productReducer.products
})

const mapDispatchToProps = (dispatch) => ({
  saveAccessToken: query => dispatch(saveAccessToken(query))
})

export default connect(
  mapStateToProps,
  mapDispatchToProps
)(Callback)
```

## 3. Access Tokenの取得（Frontend）
2では`/callback`へredirectと同時にsaveAccessTokenというメソッドを行っています。そのメソッドを作成していきます。
```
{clientId}: shopifyアプリのAPI Key
{clientSecret}: shopifyアプリのAPI Secret Key
{code}: authorization codeでpromptからredirectする際に取得できます。
{hmac}: shopifyからclient serverへのredirectやrequestのauthenticationに使います。promptからredirectする際に取得できます。
{shopOrigin}: shopify originのurl
{baseURL}: API Gateway上で設定するendpointです。[1. Lambdaの環境構築について](https://github.com/fujinaga4fracta/sandbox-spa/wiki/1.-Lambda%E3%81%AE%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)参照
```
```
export function saveAccessToken(query) {
  return async dispatch => {
    const clientId = process.env.REACT_APP_SHOPIFY_API_KEY
    const clientSecret = process.env.REACT_APP_SHOPIFY_API_SECRET
    const code = query.code
    const hmac = query.hmac
    const shopOrigin = query.shop
    const axios = axiosBase.create({
      baseURL: process.env.REACT_APP_SAVE_ACCESS_TOKEN_ENDPOINT,
      headers: {
        "Content-Type": "application/json"
      },
      responseType: "json"
    })
    await axios.get(`/?clientId=${clientId}&clientSecret=${clientSecret}&code=${code}&hmac=${hmac}&shopOrigin=${shopOrigin}`)
                .then(res => {
                  do something...
                })
                .catch(err => {
                  do something...
                })
  }
}
```

## 4. Access Tokenの取得（Backend）
次にLambda側の設定です。
`saveAccessToken.js`を以下のように設定します。ここでは、上のsaveAccessTokenのメソッドのqueryStringで渡した`clientId`、`clientSecret`、`code`、`shopOrigin`を使って、access tokenを取得し、DynamoDBにセーブしていきます。
```
'use strict';
const axiosBase = require('axios');
const AWS = require('aws-sdk');
const { v4: uuidv4 } = require('uuid');
// Set the region and create the DynamoDB service object
AWS.config.update({region: 'ap-northeast-1'});
const ddb = new AWS.DynamoDB({apiVersion: '2012-08-10'});
const crypto = require('crypto');

module.exports.saveAccessToken = async (event, context, callback) => {
  const axios = axiosBase.create({
    baseURL: `https://${event["queryStringParameters"]["shopOrigin"]}/admin/oauth/access_token`,
    headers: {
      "Content-Type": "application/json"
    },
    responseType: 'json'
  })

  const res = await axios.post('/', {
    client_id: event["queryStringParameters"]["clientId"],
    client_secret: event["queryStringParameters"]["clientSecret"],
    code: event["queryStringParameters"]["code"]
  })

  const params = {
    TableName: 'Shop',
    Item: {
      id : {S: uuidv4()},
      shopName: {S: event["queryStringParameters"]["shopOrigin"]},
      accessToken: {S: res.data.access_token}
    }
  };

  ddb.putItem(params, function(err, data) {
    if (err) {
      console.log("Error", err);
    } else {
      console.log("Success", data);
    }
  });

  const response = {
    statusCode: 200,
    headers: {
      "Access-Control-Allow-Origin": "*"
    },
    body: JSON.stringify(res.data),
  };

  return response;
};
```
無事access tokenをDBにセーブでき、2で設定したembedded appのurlに飛ぶことができたら成功です。
