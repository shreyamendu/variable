pipeline {
    agent any

    environment {
        GIT_BRANCH = 'main'
        GIT_URL = 'https://github.com/shreyamendu/variable'

        MAVEN_GOALS = 'clean verify'

        SONAR_URL = 'https://sonarcloud.io'
        SONAR_ORG = 'shreyamendu'
        SONAR_PROJECT_KEY = 'shreyamendu_variable'

        JUNIT_REPORT = 'target/surefire-reports/*.xml'
        COVERAGE_XML = 'target/site/jacoco/jacoco.xml'

        JFROG_URL = 'http://18.60.254.199:8082'
        JFROG_REPO = 'libs-snapshot-local'
        JFROG_JAR = 'target/calculator-app-1.0-SNAPSHOT.jar'
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn $MAVEN_GOALS'
            }
        }

        stage('JUnit Testing') {
            steps {
                junit allowEmptyResults: false,
                      testResults: "${env.JUNIT_REPORT}"
            }
        }

        stage('JaCoCo Coverage') {
            steps {
                sh 'test -f "$COVERAGE_XML" && ls -l "$COVERAGE_XML"'

                archiveArtifacts artifacts: "${env.COVERAGE_XML}",
                                 allowEmptyArchive: false
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQubeServer') {
                    sh '''
                        mvn sonar:sonar \
                        -Dsonar.host.url="$SONAR_URL" \
                        -Dsonar.organization="$SONAR_ORG" \
                        -Dsonar.projectKey="$SONAR_PROJECT_KEY" \
                        -Dsonar.coverage.jacoco.xmlReportPaths="$COVERAGE_XML"
                    '''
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

        stage('JFrog Deployment') {
            steps {
                sh 'test -f "$JFROG_JAR"'

                sh 'mvn deploy -DskipTests'

                archiveArtifacts artifacts: "${env.JFROG_JAR}",
                                 allowEmptyArchive: false
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Completed Successfully!'
        }

        failure {
            echo 'CI/CD Pipeline Failed!'
        }
    }
}
