Manager, which helps in Army documentation.
# Roles
* -Admin
* -Commander
* -Unauthorized

# Functionality
Admin
* -Commander creation
* -Division creation
* -Update division’s information

Commander
* -Completion of registration
* -Add new soldier
* -Division creation
* -Add ammunition
* -Update division’s information


Unauthorized 
* -Log in as commander
* -log in as admin

# Deployment
Repo: https://github.com/IT-Academy-Social-Projects-KRV/MilitaryManager

## Setup
Install Docker from [here](https://docs.docker.com/desktop/install/windows-install/);

Install node.js [v14.16.0](https://nodejs.org/de/blog/release/v14.16.0/);

Install Angular cli 'npm install -g @angular/cli';

Go to client-app folder cd client-app;

Install node packages npm install;

Build angular app ng build;

Open sln and set 'docker-compose' as startup project;

Run project;

## Dependencies and libraries
primeng - https://www.primefaces.org/primeng-v11-lts/#/

angularCLI - 14.16.0

node - v14.16.0

6.14.11

.net core 3.1

visual studio 2022 v(TODO)

Angular cli

## Docker commands

Show active containers: docker ps


Show all containers: docker ps -a


Show all images: docker images


Remove container by guid: docker rm <container_guid>


Remove image by guid: docker rmi <image_guid>


Remove all containers: docker rm $(docker ps -a -q) -f


Remove all images: docker rmi $(docker images -q) -f


