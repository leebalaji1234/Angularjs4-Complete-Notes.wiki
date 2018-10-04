* Nodejs- Install stable version from here https://nodejs.org/en/
* npm install -g npm - [-g] means global you need to set environment path for nodejs execute or nodejs cli open and run command
*angular-cli install - npm install -g @angular/cli https://cli.angular.io/
*create new project- ng version && ng new project name
* ng g component name
* ng g service servicename
* npm run build - build a  project
# **_Errors_**
* After a service on the app url 404 error
1. Solution : Goto angular.json add under assets array "assets": [
              "src/favicon.ico",
              "src/assets",
              "**src/data**"
            ],

