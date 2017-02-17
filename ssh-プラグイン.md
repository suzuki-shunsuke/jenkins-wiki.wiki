## SSH Agent Plugin

This plugin allows you to provide SSH credentials to builds via a ssh-agent in Jenkins.

https://wiki.jenkins-ci.org/display/JENKINS/SSH+Agent+Plugin

SSH の秘密鍵をjenkinsのインスタンスに配置しておく。
ビルドの設定でその秘密鍵を使うように設定する。
pipeline jobではsshagent stepが使える。

## Publish Over SSH

https://wiki.jenkins-ci.org/display/JENKINS/Publish+Over+SSH+Plugin
https://wiki.jenkins-ci.org/display/JENKINS/Publish+Over

Publish files and/or execute commands over SSH (SCP using SFTP)