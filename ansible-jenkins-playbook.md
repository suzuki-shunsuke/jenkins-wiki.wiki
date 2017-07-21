* playbook生成
* 鍵生成
* jenkins-master
  * jdk install
  * jenkins install
  * directory 作成
    * 鍵の置き場 /var/lib/jenkins/.ssh
  * credential 配置
    * /var/lib/jenkins/.ssh/id_rsa
    * 鍵を接続先ごとに分ける場合
      * /var/lib/jenkins/.ssh/{service}
      * /var/lib/jenkins/.ssh/github.com/suzuki-shunsuke/git.conf
* jenkins-slave
  * jdk install
  * 公開鍵配置