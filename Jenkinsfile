pipeline {
    agent any
    tools {
        go 'go'
    }

    stages {
        stage('build image') {
            steps {
                script {
                    echo 'Building docker image'
                    withCredentials([usernamePassword(credentialsId: 'my-github', passwordVariable: 'PASS', usernameVariable: 'USER')]) {
                        sh 'docker build -t 192.168.0.66:8082/go-webapp-sample:2.0 .'
                        sh 'echo $PASS | docker login -u $USER --password-stdin 192.168.0.66:8082'
                        sh 'docker push 192.168.0.66:8082/go-webapp-sample:2.0'
                    }
                }                
            }
        }
        
        stage('Deploy') {
            steps {
                echo 'Deploying....'
            }
        }
    }
}
