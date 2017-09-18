```groovy
/**
 * Jenkins Pipeline
 * fabric
 * 
 * Parameters
 *   branchName string
 */
node('slave-1') {
    stage('checkout') {
        checkout([
            $class: 'GitSCM',
            branches: [[name: branchName]],
            doGenerateSubmoduleConfigurations: false,
            extensions: [], submoduleCfg: [],
            userRemoteConfigs: [
                [credentialsId: 'git-dev-deploy',
                 url: 'git@github.com:suzuki-shunsuke/hello.git']]])
    }
    stage('fabric') {
        sshagent(credentials: ['jenkins-master']) {
           sh "bash infra/jenkins/fabric.sh $branchName"
	}
    }
}
```

## Event Type

* push
  * branch
* push tag
  * tag
* open pull request
  * pr id
  * from
  * to
* update pull request
  * pr id
  * from
  * to
* merge pull request
  * pr id
  * from
  * to

## branch

* feature
* master
* alpha
* beta
* prod

## config

```yaml
jobs:
 when:
    type: merge pull request
    froms:
      - alpha
      - beta
      -
```