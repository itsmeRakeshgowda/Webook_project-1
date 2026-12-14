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
        stage('1 Checkout') {
            steps { checkout scm }
        }
        stage('2 Compile') {
            steps { sh 'mvn -B clean compile' }
        }
        stage('3 PMD') {
            steps { sh 'mvn -B pmd:pmd' }
            post {
                always { recordIssues tools: [pmdParser(pattern: 'target/pmd.xml')] }
            }
        }
        stage('4 Unit test') {
            steps { sh 'mvn -B test' }
            post {
                always { junit 'target/surefire-reports/*.xml' }
            }
        }
        stage('5 Coverage') {
            steps { sh 'mvn -B cobertura:cobertura -Dcobertura.report.format=xml' }
            post {
                always {
                    recordCoverage tools: [[parser: 'COBERTURA', pattern: 'target/site/cobertura/coverage.xml']]
                }
            }
        }
        stage('6 Package') {
            steps { sh 'mvn -B package -DskipTests' }
            post {
                success { archiveArtifacts artifacts: 'target/*.war', fingerprint: true }
            }
        }
        stage('7 Docker build') {
            steps {
                sh '''
                    cp target/*.war docker/addressbook.war
                    docker build -t ${IMAGE}:${TAG} docker/
                '''
            }
        }
        stage('8 Deploy') {
            steps {
                sh '''
                    docker rm -f addressbook || true
                    docker run -d --name addressbook -p 8081:8080 ${IMAGE}:${TAG}
                    sleep 20
                    curl -fsS http://localhost:8081/addressbook/ > /dev/null
                '''
            }
        }
    }
}
