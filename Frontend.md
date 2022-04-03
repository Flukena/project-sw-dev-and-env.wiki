# Frontend
## Pull Code
* stage 1 ดึง code มาจาก Branch ```main``` ของโปรเจ็ก
``` 
stage('Pull code') {
            steps {
                git branch: 'main', url: 'https://github.com/Flukena/project-sw-dev-and-env.git'
            }
        }
```
## Download dependency
* Stage 2 ทำการดาวน์โหลดและติดตั้ง Dependency ต่าง ๆ ของตัวโปรเจค โดยใช้คำสั่ง ```cd project_dev-tools_frontend && npm install```
``` 
stage('Download dependency') {
            steps {
                sh 'cd project_dev-tools_frontend && npm install'
            }
        }
```
## Unit test
* Stage 3 ทำการทดสอบในรูปแบบของ Unit Test โดยใช้คำสั่ง ```cd project_dev-tools_frontend && npm run test```
``` 
stage('Unit test') {
            steps {
                sh 'cd project_dev-tools_frontend && npm run test'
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
```
## Component test
* Stage 4
```  
stage('Component test') {
            steps {
                echo 'npm run component test'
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
```

## Deploy
* Stage 5 ทำการ Deploy โปรเจค
``` 
stage('Deploy') {
            steps {
                echo 'Deploy'
            }
        }
```