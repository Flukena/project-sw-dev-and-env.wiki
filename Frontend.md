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
            }
        }
```
## Unit test report
* Stage 4 
``` 
stage('Test report Unit test') {
            steps {
                 publishHTML([
                    allowMissing: false, 
                    alwaysLinkToLastBuild: false, 
                    keepAll: false, 
                    reportDir: './project_dev-tools_frontend', 
                    reportFiles: 'unit-test.html', 
                    reportName: 'Unit test report', 
                    reportTitles: ''
                ])
            }
        }
```
## Coverage test report
* Stage 5
``` 
stage('Coverage test report Unit test') {
            steps {
                echo 'Coverage test report'
            }
        }
```
## Component test
* Stage 6
```  
stage('Component test') {
            steps {
                echo 'npm run component test'
            }
        }
```
## Component test report
* Stage 7
``` 
stage('Test report Component test') {
            steps {
                echo 'Test report'
            }
        }
```
## Coverage test report
* Stage 8
```  
stage('Coverage test report Component test') {
            steps {
                echo 'Coverage test report'
            }
        }
```
## Deploy
* Stage 9 ทำการ Deploy โปรเจค
``` 
stage('Deploy') {
            steps {
                echo 'Deploy'
            }
        }
```