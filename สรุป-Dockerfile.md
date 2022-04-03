## สรุปการสร้าง Dockerfile

### Frontend
* 1.กำหนด Base Image ภายใน Container ระบุให้เป็น Builder Stage
```
FROM node:16.14-alpine
```
* 2.กำหนด Working Directory
```
WORKDIR /usr/app
```
* 3. คัดลอกไฟล์ package.json และ package-lock.json เข้าไปยัง Working Directory
```
COPY package.json .
COPY package-lock.json .
```
* 4. ทำการ ติดตั้ง Dependencies ที่อยู่ใน package.json 
```
RUN npm install
```
* 5. จะทำการคัดลอก Source code ทั้งหมดเข้าไปยัง Container Image
```
COPY . .
```
* 6. กำหนดคำสั่งสำหรับรัน container
```
CMD ["npm", "start"]
```

### Backend
* 1.กำหนด Base Image ภายใน Container ระบุให้เป็น Builder Stage
```
FROM node:16.14-alpine
```
* 2.กำหนด Working Directory
```
WORKDIR /usr/app
```
* 3. คัดลอกไฟล์ package.json และ package-lock.json เข้าไปยัง Working Directory
```
COPY package.json .
COPY package-lock.json .
```
* 4. ทำการ ติดตั้ง Dependencies ที่อยู่ใน package.json 
```
RUN npm install
```
 * 5. จะทำการคัดลอก Source code ทั้งหมดเข้าไปยัง Container Image
```
COPY . .
```
 * 6. กำหนดคำสั่งสำหรับรัน container
```
CMD ["npm", "start"]
```

### Dockercompose 

