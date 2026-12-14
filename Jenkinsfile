pipeline {
    agent { label 'maven' }
    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }
    environment {
        IMAGE = 'addressbook'
        TAG   = "v${BUILD_NUMBER}"
    }
    stages {
        stage('1 Compile') {
            steps {
                sh 'mvn -B clean compile'
            }
        }
        stage('2 Code Review') {
            steps {
                sh 'mvn -B pmd:pmd'
            }
            post {
                always {
                    archiveArtifacts artifacts: 'target/pmd.xml', allowEmptyArchive: true
                }
            }
        }
        stage('3 Unit Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
        stage('4 Package') {
            steps {
                sh 'mvn -B package -DskipTests'
            }
            post {
                success {
                    archiveArtifacts artifacts: 'target/*.war', fingerprint: true
                }
            }
        }
        stage('5 Deploy') {
            steps {
                sh '''
                    cp target/*.war docker/addressbook.war
                    docker build -t ${IMAGE}:${TAG} docker/
                    docker rm -f addressbook || true
                    docker run -d --name addressbook -p 8081:8080 ${IMAGE}:${TAG}
                    sleep 20
                    curl -fsS http://localhost:8081/addressbook/ > /dev/null
                '''
            }
        }
    }
}
