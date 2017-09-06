## ssh 鍵の管理

鍵の種類 | 公開鍵 | 秘密鍵
--- | --- | ---
GitHubのデプロイキー | GitHub | Jenkins Master /var/lib/jenkins/.ssh/github.com
jenkinsユーザが他のサーバにsshログインするための鍵 | ログイン先のサーバの~/.ssh/authorized_keys | /var/lib/jenkins/.ssh/id_rsa

## Jenkinsfile


## LDAP


## GitHubフック

### Push

### Merge