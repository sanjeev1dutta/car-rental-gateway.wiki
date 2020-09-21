# **Welcome to the car-rental-gateway wiki!**

## This codebase is created based on hypothetical requirements (accordingly named) laid down below, for developers' reference

**Requirements - Status**
1. PII is not stored in booking **DONE**
2. The location of PII storage can be defined by customer residence country **DONE**
3. Customer data is separated by distributor **DONE**
4. Customer data lookup is fast **DONE**

**Features - Status**
1. As a distributor, I am able to store, modify, retrieve, delete customer data **DONE**
2. As a distributor, I am able to search customer data by knowing the name or e-mail address of the customer **DONE**

**There are two separate REST API based projects:**
1. car-rental-gateway (git link: https://github.com/sanjeev1dutta/car-rental-gateway)
   This corresponds to expose endpoints allowing user to, signup to portal, create/storing/retrieve/delete bookings (also includes customer details but saved elsewhere using #2 customer-pii endpoint below)

2. customer-pii (git link: https://github.com/sanjeev1dutta/customer-pii)
   This project meant for two redundant deployments wherein individual deployment is responsible for storing customer PII data depending upon their country of residence (e.g. countryA, or countryB).

**Environment Prerequisites:**
1. NodeJS & NPM
2. Docker

**Tools/Technologies/Libraries:**
* VS Code (IDE)
* [Robo 3T](https://robomongo.org/) (MongoDB Management Tool)
* NodeJS (TypeScript)
* NestJS
* TypeORM
* axios
* bcrypt
* class-validator class-transformer
* passport (Bearer JWT token)
* [Swagger](https://swagger.io/tools/swagger-ui/) (Interface Description Language for describing RESTful APIs)
* [MongoDB](https://hub.docker.com/_/mongo)


**Steps to Run:**
1. git clone (car-rental-gateway)
2. git clone (customer-pii)
3. once more, git clone (customer-pii) in a separate than step #2
4. Deploy MongoDB as docker container
   <Command Prompt> docker run --name mongo -p 27017:27017 -d mongo
5. Navigate (in command window) to #1 step folder location in local
   5.1 <Command Prompt> npm run start:dev
6. Navigate (in command window) to #2 step folder location in local
   **6.1.** Command Prompt> set PORT=4000
   **6.2** Command Prompt> set PIIDB=EU
   **6.1** Command Prompt> npm run start:dev
7. Navigate (in command window) to #3 step folder location in local
   **7.1** <Command Prompt> set PORT=5000
   **7.2** <Command Prompt> set PIIDB=USA
   **7.3** <Command Prompt> npm run start:dev
8. Open three browser windows/tabs
   **8.1** Tab 1: Navigate to 'http://localhost:3000/swagger'
   **8.2** Tab 2: Navigate to 'http://localhost:4000/swagger'
   **8.3** Tab 3: Navigate to 'http://localhost:5000/swagger'


**Screenshots:**
![https://drive.google.com/file/d/1BsNRXwC2saGue0qbRmEsTJEYQDu7bPIK/view?usp=sharing](image1)