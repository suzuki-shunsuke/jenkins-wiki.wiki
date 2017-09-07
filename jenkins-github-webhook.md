https://developer.aiming-inc.com/infra/jenkins-github-webhook-collaboration/

* 特定のタグがpushされたらデプロイ
* 特定のブランチにマージされたらデプロイ

---

デプロイ先の環境をparamによって切り替える

## Jenkins 標準Webhook

* ビルドのパラメータ化から文字列を選び、名前:payload、デフォルト値:none等と設定しておく
  -> $payload という変数にJSONが入るので好きにパースする

## Events

* PR -> test
* Merge -> test, deploy

---

1. endpointとなるスクリプトはmasterに置く
2. payloadによってブランチをチェックアウト
3. test, deployを実行

---

* tagがpushされたらデプロイ
* tagのpushはpayload.commitsが空の配列、 payload.refが"refs/tags/*"