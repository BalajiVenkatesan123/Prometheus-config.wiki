# For debian/ubuntu distro

### java installation

- update os the latest version

`sudo apt update`

- install compatible java version (java 11 or 17)

`sudo apt install openjdk-11-jdk`

- to check the installed version

`java -version`


### jenkins installation

- run the following command to download jenkins package

`curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \`
  
`/usr/share/keyrings/jenkins-keyring.asc > /dev/null`

`echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \`
  
`https://pkg.jenkins.io/debian-stable binary/ | sudo tee \`
  
`/etc/apt/sources.list.d/jenkins.list > /dev/null`

- once done run the following command

`sudo apt-get update`

`sudo apt-get install jenkins`


### Start jenkins 

- You can enable the Jenkins service to start at boot with the command:

`sudo systemctl enable jenkins`

- You can start the Jenkins service with the command:

`sudo systemctl enable jenkins`

- You can start the Jenkins service with the command:

`sudo systemctl status jenkins`


