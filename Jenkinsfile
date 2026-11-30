pipeline {
    agent any
    stages {

        stage('Build') {
            steps {
                echo "Building the war"
            }
        }

        stage("Deploy to QA") {
            steps {
                echo "Deploying to QA"
            }
        }

        stage('Pull Docker Images') {
            parallel{
                stage('Pull Data driven image'){ 
                    steps {
                    sh 'docker pull sowmyabu/datadrivenapi:2.0'
            }
        }
            stage('Pull Restful Booker image'){ 
                steps {
                sh 'docker pull sowmyabu/restfullapi:3.0'
            }
        }
               
            
            
        }
    }

        stage('Run API Test Cases in parallel') {
            parallel{
                 stage('Run datadriven test'){
                steps {
                sh 'docker run -v $(pwd)/newman:/app/results sowmyabu/datadrivenapi:2.0'
            } 

          }
               stage('Run restfull Api'){
                steps {
                sh 'docker run -v $(pwd)/newman:/app/results sowmyabu/restfullapi:3.0'
            } 
            
          }
        }
           
            
        }

        stage('Publish HTML Extra Report') {
            parallel{
                stage('Publish datadriven report'){
                    steps {
                publishHTML([
                    allowMissing: false,
                    alwaysLinkToLastBuild: false,
                    keepAll: true,
                    reportDir: 'newman',
                    reportFiles: 'datadriven.html',
                    reportName: 'DataDriven HTML Extra API Report',
                    reportTitles: ''
                ])
            }

                }
                stage('Publish restful api report'){
                    steps {
                publishHTML([
                    allowMissing: false,
                    alwaysLinkToLastBuild: false,
                    keepAll: true,
                    reportDir: 'newman',
                    reportFiles: 'restful.html',
                    reportName: 'RestfulAPI HTML Extra API Report',
                    reportTitles: ''
                ])
            }

                }
            }
            
        }

        stage("Deploy to PROD") {
            steps {
                echo "Deploying to PROD"
            }
        }
    }
}
