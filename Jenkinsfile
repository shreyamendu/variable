
pipeline {
    agent any

    stages {

        stage('Maven Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('JUnit Test') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQubeServer') {
                    sh '''
                        mvn sonar:sonar \
                        -Dsonar.projectKey=shreyamendu_variable \
                        -Dsonar.organization=shreyamendu \
                        -Dsonar.host.url=https://sonarcloud.io
                    '''
                }
            }
        }

        stage('Maven Verify') {
            steps {
                sh 'mvn verify'
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                    fingerprint: true
            }
        }

        stage('JFrog Deployment') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'variableJfrog',
                        usernameVariable: 'JFROG_USER',
                        passwordVariable: 'JFROG_TOKEN'
                    )
                ]) {
                    sh '''
                        mkdir -p ~/.m2

                        cat > ~/.m2/settings.xml <<EOF
<settings>
    <servers>
        <server>
            <id>jfrog-releases</id>
            <username>${JFROG_USER}</username>
            <password>${JFROG_TOKEN}</password>
        </server>
        <server>
            <id>jfrog-snapshots</id>
            <username>${JFROG_USER}</username>
            <password>${JFROG_TOKEN}</password>
        </server>
    </servers>
</settings>
EOF

                        mvn deploy
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
            echo 'Artifact uploaded to JFrog!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
