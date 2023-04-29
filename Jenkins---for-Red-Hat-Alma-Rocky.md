### java installation

- update os the latest version

`sudo yum update`

- install compatible java version (java 11 or 17)

`sudo yum install openjdk-11-jdk`

- to check the installed version

`java -version`


### jenkins installation

- run the following command to download jenkins package

`sudo wget -O /etc/yum.repos.d/jenkins.repo \`
   
 `https://pkg.jenkins.io/redhat-stable/jenkins.repo`

`sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key`

- once done run the following command

`sudo yum update`

`sudo yum install jenkins`


### Start jenkins 

- You can enable the Jenkins service to start at boot with the command:

`sudo systemctl enable jenkins`

- You can start the Jenkins service with the command:

`sudo systemctl enable jenkins`

- You can start the Jenkins service with the command:

`sudo systemctl status jenkins`


