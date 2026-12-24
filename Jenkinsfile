/* pipeline {
    agent {
        node {
            label 'AGENT-1'
        }
    }
    environment {
        PROJECT_NAME = "roboshop"
        ENVIRONMENT = "dev"
        COMPONENT = "catalogue"
        appVersion = ""
        ACC_ID = "160932097178"
    }
    options {
        timeout(time: 10, unit: 'MINUTES') 
        disableConcurrentBuilds()
    }
    stages{
        stage("Read Version"){
            steps {
                script{
                    def packageJSON = readJSON file: 'package.json'
                    appVersion = packageJSON.version
                    echo "app version: ${appVersion}"
                }
            }
        } 
        stage("Install dependencies") {
            steps {
                script{
                    sh """
                        npm install
                    """
                }
            }
        }
        stage('Unit Test') {
            steps {
                script{
                    sh """
                        npm test
                    """
                }
            }
        }
/*         stage('Sonar Scan'){
            environment {
                def scannerHome = tool 'sonar-8.0'
            }
            steps {
                script{
                    withSonarQubeEnv('sonar-server') {
                        sh  "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }
        stage('Quality Gate') {
            steps {
                timeout(time: 1, unit: 'HOURS') {
                    // Wait for the quality gate status
                    // abortPipeline: true will fail the Jenkins job if the quality gate is 'FAILED'
                    waitForQualityGate abortPipeline: true 
                }
            }
        } */
        // stage('Dependabot Security Gate') {
        //     environment {
        //         GITHUB_OWNER = 'amaranath-devops'
        //         GITHUB_REPO  = 'catalogue'
        //         GITHUB_API   = 'https://api.github.com'
        //         GITHUB_TOKEN = credentials('GITHUB_TOKEN')
        //     }

        //     steps {
        //         script{
        //             /* Use sh """ when you want to use Groovy variables inside the shell.
        //             Use sh ''' when you want the script to be treated as pure shell. */
        //             sh '''
        //             echo "Fetching Dependabot alerts..."

        //             response=$(curl -s \
        //                 -H "Authorization: token ${GITHUB_TOKEN}" \
        //                 -H "Accept: application/vnd.github+json" \
        //                 "${GITHUB_API}/repos/${GITHUB_OWNER}/${GITHUB_REPO}/dependabot/alerts?per_page=100")

        //             echo "${response}" > dependabot_alerts.json

        //             high_critical_open_count=$(echo "${response}" | jq '[.[] 
        //                 | select(
        //                     .state == "open"
        //                     and (.security_advisory.severity == "high"
        //                         or .security_advisory.severity == "critical")
        //                 )
        //             ] | length')

        //             echo "Open HIGH/CRITICAL Dependabot alerts: ${high_critical_open_count}"

        //             if [ "${high_critical_open_count}" -gt 0 ]; then
        //                 echo "❌ Blocking pipeline due to OPEN HIGH/CRITICAL Dependabot alerts"
        //                 echo "Affected dependencies:"
        //                 echo "$response" | jq '.[] 
        //                 | select(.state=="open" 
        //                 and (.security_advisory.severity=="high" 
        //                 or .security_advisory.severity=="critical"))
        //                 | {dependency: .dependency.package.name, severity: .security_advisory.severity, advisory: .security_advisory.summary}'
        //                 exit 1
        //             else
        //                 echo "✅ No OPEN HIGH/CRITICAL Dependabot alerts found"
        //             fi
        //             '''
                    
        //         }
        //     }
        // }
        
        
//         stage('Build Image') {
//             steps {
//                 withAWS(region: 'us-east-1', credentials: 'aws-creds') {
//                     sh """
//                         aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin ${ACC_ID}.dkr.ecr.us-east-1.amazonaws.com

//                         docker build -t ${ACC_ID}.dkr.ecr.us-east-1.amazonaws.com/${PROJECT_NAME}/${COMPONENT}:${appVersion} .

//                         docker images

//                         docker push ${ACC_ID}.dkr.ecr.us-east-1.amazonaws.com/${PROJECT_NAME}/${COMPONENT}:${appVersion}
//                     """
//                 }
//             }
//         }

//         stage('Trivy Scan') {
//             steps {
//                 script {
//                     sh """
//                         trivy image \
//                         --scanners vuln \
//                         --severity HIGH,CRITICAL \
//                         --pkg-types os,library \
//                         --exit-code 1 \
//                         --format table \
//                         ${ACC_ID}.dkr.ecr.us-east-1.amazonaws.com/${PROJECT_NAME}/${COMPONENT}:${appVersion}
//                     """
//                 }
//             }
//         }

//         post {
//             always {
//                 echo 'I will always say Hello again!'
//                 cleanWs()
//             }
//             success {
//                 echo 'I will run if success'
//             }
//             failure {
//                 echo 'I will run if failure'
//             }
//             aborted {
//                 echo 'pipeline is aborted'
//             }
//         }
//     }
// } */





pipeline {
    agent {
        node {
            label 'AGENT-1'
        }
    }

    environment {
        PROJECT_NAME = "roboshop"
        ENVIRONMENT  = "dev"
        COMPONENT    = "catalogue"
        APP_VERSION  = ""
        ACC_ID       = "160932097178"
        AWS_REGION   = "us-east-1"
    }

    options {
        timeout(time: 10, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    stages {

        stage("Read Version") {
            steps {
                script {
                    def packageJSON = readJSON file: 'package.json'
                    env.APP_VERSION = packageJSON.version.toString()

                    echo "App version: ${env.APP_VERSION}"
                }
            }
        }

        stage("Install Dependencies") {
            steps {
                sh 'npm install'
            }
        }

        stage('Unit Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Build Image') {
            steps {
                script {
                    env.IMAGE_URI = "${env.ACC_ID}.dkr.ecr.${env.AWS_REGION}.amazonaws.com/${env.PROJECT_NAME}/${env.COMPONENT}:${env.APP_VERSION}"

                    sh '''
                        docker build -t "$IMAGE_URI" .
                        docker images
                    '''
                }
            }
        }

        stage('Trivy Scan') {
            steps {
                sh '''
                    trivy image \
                    --scanners vuln \
                    --severity HIGH,CRITICAL \
                    --pkg-types os,library \
                    --exit-code 1 \
                    --format table \
                    "$IMAGE_URI"
                '''
            }
        }

        stage('Push Image') {
            steps {
                withAWS(region: 'us-east-1', credentials: 'aws-creds') {
                    sh '''
                        aws ecr get-login-password --region "$AWS_REGION" | \
                        docker login --username AWS --password-stdin \
                        "$ACC_ID.dkr.ecr.$AWS_REGION.amazonaws.com"

                        docker push "$IMAGE_URI"
                    '''
                }
            }
        }
    }

    post {
        always {
            echo 'I will always say Hello again!'
            cleanWs()
        }

        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline execution failed!'
        }

        aborted {
            echo 'Pipeline was aborted!'
        }
    }
}
