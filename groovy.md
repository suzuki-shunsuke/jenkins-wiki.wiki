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