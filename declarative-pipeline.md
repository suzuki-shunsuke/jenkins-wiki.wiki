* https://jenkins.io/doc/book/pipeline/syntax/#declarative-pipeline

---
Jenkins Pipeline

* http://www.kaizenprogrammer.com/entry/2017/02/14/230714
* https://jenkins.io/doc/book/pipeline/

## declarative pipeline vs scripted pipeline

declarative pipelineのほうが新しい構文であり、declarative pipelineを使えば良い

## Declarative pipeline

```groovy
pipeline {
    agent any 

    stages {
        stage('Build') { 
            steps { 
                sh 'make' 
            }
        }
        stage('Test'){
            steps {
                sh 'make check'
                junit 'reports/**/*.xml' 
            }
        }
        stage('Deploy') {
            steps {
                sh 'make publish'
            }
        }
    }
}
```

### agent: どのnodeで実行するか

```
agent any
```

任意のnodeで実行する

labelを使って制限すべき

```groovy
agent { 
  label 'linux'
}
```

ラベルの付け方がわからない場合、`type-1` とでもしておく。