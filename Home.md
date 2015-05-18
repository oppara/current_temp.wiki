プロフィール用画像を作成したソフト  
[Logo Pop Free](https://itunes.apple.com/jp/app/logo-pop-free/id919007298?mt=12)


## heroku 設定

毎時7,8分頃に更新されるので、10分頃にschedulerを実行させると吉

```shell
% heroku create
% heroku addons:add scheduler:standard

# schedulerからphpを実行させるために必要
% heroku config:set LD_LIBRARY_PATH=/app/php/ext:/app/apache/lib

# twitter設定
% heroku config:set CONSUMER_KEY=consumer_key
% heroku config:set CONSUMER_SECRET=consumer_secret
% heroku config:set ACCESS_TOKEN=access_token
% heroku config:set ACCESS_TOKEN_SECRET=access_token_secret

# Mailgun設定 https://mailgun.com/
% heroku config:set MAILGUN_API_KEY=mailgun_api_key
% heroku config:set MAILGUN_DOMAIN=mailgun_domain
% heroku config:set MAILGUN_FROM_ADDRESS=from@example.com
% heroku config:set MAILGUN_TO_ADDRESS=to@example.com

# 環境変数一覧
% heroku config

# デプロイ
% git push heroku master

# ログ確認
% heroku logs --tail
```