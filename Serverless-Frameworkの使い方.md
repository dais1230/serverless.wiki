まずはserverlessをインストールします。

`npm install -g serverless`

`serverless create -t aws-ruby -p serverless`

(-tはtemplateで`aws-ruby`の他に、`aws-nodejs`などがある。-pはpathで好きな名前を命名する。今回は`serverless`とする）

これで、`serverless-yml`が作成されるので、以下のように編集します。
```
service: serverless
provider:
  name: aws
  runtime: ruby2.5
  stage: default
  region: ap-northeast-1
functions:
  fetchProducts:
    handler: handler.fetchProducts
```

次に`handler.rb`を以下のように編集します。
```
require 'json'
require 'shopify_api'

def fetch_products(event:, context:)
  shop_url = "https://#{ENV['API_KEY']}:#{ENV['PASSWORD']}@#{ENV['SHOP_NAME']}.myshopify.com"
  ShopifyAPI::Base.site = shop_url
  ShopifyAPI::Base.api_version = '2020-04'
  
  page = 1
  count = ShopifyAPI::Product.count
  puts "Found #{count} products in Shopify"
  if count > 0
    product_details = []
    page += count.divmod(50).first
    while page > 0
      products = ShopifyAPI::Product.find(:all, params: {limit: 50})
      
      product_details += products.map {|p| {
        id: p.id,
        title: p.title,
        price: p.variants[0].price,
        images: p.images[0].src
      }}
      page -= 1
    end
  end

  headers = {
    "Content-Type": 'application/json',
    "Access-Control-Allow-Methods": "GET, POST",
    "Access-Control-Allow-Origin": "*"
  }
  
  { statusCode: 200, headers: headers, body: JSON.generate(product_details) }
end
```

ここまで編集したらデプロイします。

`cd serverless`

`sls deploy`

デプロイが完了したら、lambdaのfunctionページを開きます。
<img width="1280" alt="スクリーンショット 2020-08-11 19 15 17" src="https://user-images.githubusercontent.com/21375060/89921955-12696400-dc07-11ea-89b9-77424f8cce15.png">
`serverless-default-fetchProducts`というfunctionが作成されているので、そのfunctionに[API Gateway、layer、環境変数を設定](https://github.com/FractaJP/sandbox-spa/wiki/1.-Lambda%E3%81%AE%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#12-api-gateway%E3%82%BB%E3%83%83%E3%83%88%E3%82%A2%E3%83%83%E3%83%97)していきます。

これで完了です。

※ `handler.rb`でfunction名を`handler_products`のようにSnake caseにしてしまうと、エラーになってしまいます。Camel caseに統一しましょう。