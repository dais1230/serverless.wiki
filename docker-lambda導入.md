AMS Lambdaをデバッグする際、都度deployをし、Cloud Watchでログを確認するのでは開発効率が下がるため、ローカル環境で開発する際にはdocker-lambdaを使用するのが良い。

https://github.com/lambci/docker-lambda

### 1. localでlambda functionを検証
ドキュメントにもある通り、以下のコマンドを入力することで、自動でdocker imageを見つけ、functionをlocal上で走らせてくれる。

`docker run [--rm] -v <code_dir>:/var/task [-v <layer_dir>:/opt] lambci/lambda:build-<runtime> <build-cmd>`


今回のfetchProductsの例では以下。（引数にqueryStringParametersなどを渡す必要がある。)
`docker run --rm -v "$PWD":/var/task lambci/lambda:nodejs12.x fetchProducts.fetchProducts`


### 2. ビルド用のDockerfileを記述
TBD...