# Backend
## Pull Code
* stage 1 ดึง code มาจาก Branch ```main``` ของโปรเจ็ก
``` 
stage('Pull code') {
            steps {
                checkout scm            }
        }
```
## Download dependency
* Stage 2 ทำการดาวน์โหลดและติดตั้ง Dependency ต่าง ๆ ของตัวโปรเจค โดยใช้คำสั่ง ```cd project_dev-tools_server && npm install```
``` 
stage('Download dependency') {
            steps {
                sh 'cd project_dev-tools_server && npm install'
            }
        }
```
## Unit test
* Stage 3 ทำการทดสอบในรูปแบบของ Unit Test โดยใช้คำสั่ง ```npm run test```
  * Stage 3.1 สร้าง Unit Test Report
  * Stage 3.2 สร้าง Unit Test Coverage Report
``` 
stage('Unit test') {
            steps {
                dir('./project_dev-tools_server') {
                    sh 'npm run test'

                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage/lcov-report",
                        reportFiles: "index.html",
                        reportName: 'Coverage Unit Test Report'
                ]
                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage",
                        reportFiles: "report.html",
                        reportName: 'Unit Test Report'
                ]
                }
            }
        }
```
## Component test
* Stage 4 ทำการทดสอบในรูปแบบของ Component test
```  
stage('Component test') {
            steps {
                echo 'npm run component test'
                publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./project_dev-tools_server/coverage/lcov-report",
                        reportFiles: "index.html",
                        reportName: 'Coverage Component Test Report'
                ]
                publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./project_dev-tools_server/coverage",
                        reportFiles: "report.html",
                        reportName: 'Component Test Report'
                ]
            }
        }
```
## Code coverage report
* stage 5 ทำการสร้าง Code coverage report
```
stage("Code coverage report") {
            steps {
                clover(cloverReportDir: 'project_dev-tools_server/coverage', cloverReportFileName: 'clover.xml',
                    healthyTarget: [methodCoverage: 70, conditionalCoverage: 80, statementCoverage: 80],
                    unhealthyTarget: [methodCoverage: 50, conditionalCoverage: 50, statementCoverage: 50],
                    failingTarget: [methodCoverage: 0, conditionalCoverage: 0, statementCoverage: 0]
                )
            }
}
```
## Deploy
* Stage 6 ทำการ Deploy โปรเจค
``` 
stage('Deploy') {
            steps {
                echo 'Deploy'
            }
        }
```