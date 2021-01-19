### ShopifyのAuthenticationについて
Shopifyでは認証にOauthを使用する必要があります。
[Shopify Oauth チュートリアル](https://shopify.dev/tutorials/authenticate-with-oauth)

上のチュートリアルに沿った実装をしなければならないため、もう少し簡単にできる方法はないかリサーチしました。

### Auth0 vs Cognito
数ある認証サービスの中で、最もポピュラーな2つを検証しました。

[各認証サービスの比較検討についての資料](https://s-takayanagi.booth.pm/items/1837928)

Auth0には[Shopify Social Connection](https://auth0.com/docs/connections/social/shopify)というものがあります。しかし、[現状では単体のストアにしか対応していません。
](https://community.auth0.com/t/shopify-connection-is-severely-limited/17189)

実装する際にはじめにstore domainが要求され、スマレジアプリのように複数のstoreの認証に対応させるためには都度oauthをカスタマイズする必要があるため、複数のストアをターゲットとしているパブリックアプリでは使えません。

CognitoにはそもそもShopifyとOauthの連携できるというような機能はないため、Oauthの部分は自作する必要があります。


### 結論
現状、上記Oauthの部分はLambda+API Gateway + DynamoDBで自作し、他AWSサービスと連携する際に、CognitoのID Pool、User Poolが有用と感じた場合にCognitoを導入するという方針が良さそうです。