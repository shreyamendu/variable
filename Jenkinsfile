pipeline {
    agent any

        environment {

        // Git Configuration
        GIT_BRANCH = 'main'
        GIT_URL = 'https://github.com/shreyamendu/variable'

        // Maven Configuration
        MAVEN_GOALS = 'clean verify'

        // SonarQube Cloud Configuration
        SONAR_URL = 'https://sonarcloud.io'
        SONAR_ORG = 'shreyamendu'
        SONAR_PROJECT_KEY = 'shreyamendu_variable'

        // JUnit Report
        JUNIT_REPORT = 'target/surefire-reports/*.xml'

        // JaCoCo Coverage Report
        COVERAGE_XML = 'target/site/jacoco/jacoco.xml'

        // JFrog Artifactory Configuration
        JFROG_URL = 'http://18.60.254.199:8082'
        JFROG_REPO = 'libs-snapshot-local'
        JFROG_SERVER_ID = 'jfrog-snapshots'
        JFROG_JAR = 'target/calculator-app-1.0-SNAPSHOT.jar'
    }

    stages {

        stage('Git Checkout') {
            steps {
                git branch: "${env.GIT_BRANCH}",
                    url: "${env.GIT_URL}"
            }
        }

        stage('Environment Variables Analysis') {
            steps {
                echo "Git Branch: ${env.GIT_BRANCH}"
                echo "Git URL: ${env.GIT_URL}"
                echo "Maven Goals: ${env.MAVEN_GOALS}"

                echo "Sonar URL: ${env.SONAR_URL}"
                echo "Sonar Organization: ${env.SONAR_ORG}"
                echo "Sonar Project Key: ${env.SONAR_PROJECT_KEY}"

                echo "JUnit Report: ${env.JUNIT_REPORT}"
                echo "Coverage XML: ${env.COVERAGE_XML}"

                echo "JFrog URL: ${env.JFROG_URL}"
                echo "JFrog Repository: ${env.JFROG_REPO}"
                echo "JFrog Server ID: ${env.JFROG_SERVER_ID}"
                echo "JFrog JAR: ${env.JFROG_JAR}"
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn $MAVEN_GOALS'
            }
        }

        stage('JUnit Test Report') {
            steps {
                junit testResults: "${env.JUNIT_REPORT}"
            }
        }

        stage('JaCoCo Coverage') {
            steps {
                script {
                    if (!fileExists(env.COVERAGE_XML)) {
                        error "Coverage report not found: ${env.COVERAGE_XML}"
                    }
                }

                archiveArtifacts artifacts: "${env.COVERAGE_XML}"
            }
        }

        stage('SonarQube Cloud Analysis') {
            steps {
                withSonarQubeEnv('SonarQubeServer') {
                    withCredentials([
                        string(
                            credentialsId: 'sonarcloud-token',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {
                        sh '''
                            mvn sonar:sonar \
                            -Dsonar.host.url="$SONAR_URL" \
                            -Dsonar.organization="$SONAR_ORG" \
                            -Dsonar.projectKey="$SONAR_PROJECT_KEY" \
                            -Dsonar.coverage.jacoco.xmlReportPaths="$COVERAGE_XML" \
                            -Dsonar.token="$SONAR_TOKEN"
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Verify JAR') {
            steps {
                script {
                    if (!fileExists(env.JFROG_JAR)) {
                        error "JAR file not found: ${env.JFROG_JAR}"
                    }
                }

                echo "JAR ready: ${env.JFROG_JAR}"
            }
        }

        stage('Deploy to JFrog Artifactory') {
            steps {
                configFileProvider([
                    configFile(
                        fileId: 'jfrog-maven-settings',
                        variable: 'MAVEN_SETTINGS_FILE'
                    )
                ]) {
                    sh '''
                        mvn deploy \
                        -DskipTests \
                        -s "$MAVEN_SETTINGS_FILE" \
                        -DaltDeploymentRepository="$JFROG_SERVER_ID::${JFROG_URL%/}/artifactory/$JFROG_REPO"
                    '''
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: "${env.JFROG_JAR}",
                allowEmptyArchive: true
            )
        }

        success {
            echo 'CI/CD Pipeline Completed Successfully!'
        }

        failure {
            echo 'CI/CD Pipeline Failed!'
        }
    }
}
