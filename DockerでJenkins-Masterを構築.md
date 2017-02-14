* https://hub.docker.com/_/jenkins/

```yaml
version: '2'
services:
  jenkins:
    image: jenkins:2.32.2
    ports:
    - "8080:8080"
    - "50000:50000"
    volumes:
    - /your/home:/var/jenkins_home  # pluginや設定ファイル
```