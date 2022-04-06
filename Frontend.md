# Frontend
## Pull Code
* stage 1 ดึง code มาจาก Branch ```main``` ของโปรเจ็ก
``` 
stage('Pull code') {
            steps {
                checkout scm
            }
        }
```
## Download dependency
* Stage 2 ทำการดาวน์โหลดและติดตั้ง Dependency ต่าง ๆ ของตัวโปรเจค โดยใช้คำสั่ง ```cd project_dev-tools_frontend && npm install```
``` 
stage('Download dependency') {
            steps {
                sh 'cd project_dev-tools_frontend && rm -rf node_modules/'
                sh 'cd project_dev-tools_frontend && npm install'
            }
        }
```
## Unit test
* Stage 3 ทำการทดสอบในรูปแบบของ Unit Test โดยใช้คำสั่ง ```npm run test:unit```
  * Stage 3.1 สร้าง Unit Test Report
  * Stage 3.2 สร้าง Unit Test Coverage Report
``` 
stage('Unit test') {
            steps {
                dir('./project_dev-tools_frontend') {
                sh 'npm run test:unit'
                publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage/lcov-report",
                        reportFiles: "index.html",
                        reportName: 'Unit Test Coverage Report'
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
```
## Component test
* Stage 4 ทำการทดสอบในรูปแบบของ Component test โดยใช้คำสั่ง ```npm run cypress:run```
  * Stage 3.1 สร้าง Component Test Report
  * Stage 3.2 สร้าง Component Test Coverage Report
```  
stage('Component test') {
            steps {
                dir('./project_dev-tools_frontend')  {
                sh 'npm run cypress:run'
                publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage/lcov-report",
                        reportFiles: "index.html",
                        reportName: 'Coverage Component Test Report'
                ]
                publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage",
                        reportFiles: "report.html",
                        reportName: 'Component Test Report'
                ]
            }
            }
        }
```
## Code coverage report
* stage 5 ทำการสร้าง Code coverage report
```
stage("Code coverage report") {
            steps {
                clover(cloverReportDir: 'project_dev-tools_frontend/coverage', cloverReportFileName: 'clover.xml',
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