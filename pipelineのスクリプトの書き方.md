http://knowledge.sakura.ad.jp/knowledge/5293/
http://knowledge.sakura.ad.jp/knowledge/5433/

```
node {
  stage '＜ステージ名＞'
    ＜そのステージで実行する処理＞
    ：
  stage '＜ステージ名＞'
    ＜そのステージで実行する処理＞
    ：
}
```

slaveで実行する場合

```
node('スレーブ名') {
```

パイプラインで実行する処理をスクリプトにしておく

```
sh "cd dist && ansible-playbook -i app/inventory app/playbook.yml"
```