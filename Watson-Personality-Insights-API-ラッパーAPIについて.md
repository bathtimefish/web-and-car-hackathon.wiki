# API仕様

Swaggerで記述しています。

https://raw.githubusercontent.com/bathtimefish/web-and-car-hackathon/master/api/swagger/swagger.yaml

[Swagger Editor](http://editor.swagger.io/#/)で File -> Import URL に上記のURLを入力するとAPI仕様を確認できます。

# heroku app

## APP URL

https://personality-insights.herokuapp.com/

## Personality Insights

https://personality-insights.herokuapp.com/personality/insights

# ラッパーAPIテストページ

http://bathtimefish.github.io/web-and-car-hackathon/examples/watsontest.html

jQueryでラッパーAPIにアクセスし結果を取ってくるサンプルです。

# APIを蹴るときの注意事項

Bluemix無料枠の制限でPersonality Insightsは100コール/月らしいです。
開発中に蹴りすぎるとover quotaになってアクセスできなくなるのでサンプルのオブジェクトを一度取ってそれを使い回す開発をおすすめします。

あれ、でもさっきアカウントとったから30日間無料枠なのかな。よくわかんねえや。