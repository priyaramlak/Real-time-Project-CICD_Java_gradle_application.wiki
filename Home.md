Welcome to the Real-time-Project-CICD_Java_gradle_application wiki!

-->It is a Java based application written using spring boot frame work

Perquisites

Jenkins server, Sonarqube, Nexus and Kubernetes cluster

======================
Jenkins--Pipeline project

* Pipeline- select Pipeline script from scm
* Install sonarqube plugins
* Configure the sonarquebe server details in configure systems (Sonarqube token need to generate and add to jenkins)
* Also need to create webhook to have communication between jenkins and sonarqube To create webhook navigate to administration --> configuration --> 
 webhooks --> then provide name and url of your jenkins sufixed with /sonarqube-webhook/

* Install Docker plugins also
* Going to write Jenkins file(Groovy script)
  gradlew (The file is there in git hub)
  sh './gradlew sonarqube - This is will help to push the code to sonar qube to check the code quality
 * it should pass the quality gates rules in sonar qube and by default we will have some quality checks in sonarqube
 * It will wait for the 1 hr for the quality check and if the status is ok then it will proceed further else it will fail
 ===============================
Create Nexus private repo

* Nexus default port 8081
* On Jenkins we need to install docker
* Now create repository in nexus (docker hosted)
* Once we created the repository we need to add the nexus address in Jenkins server in the path- /etc/docker/daemon.json
{ "insecure-registries":["nexus_machine_ip:8083"] }

* once this is done, from jenkins host you can try "docker login -u nexus_username -p nexus_pass nexus_ip:8083"

=====================================

*Create a docker file to build the code and deploy to tomcat server
* And then write jenkins file to build the docker file and push to nexus repository
============================
Using Datree plugin , going to identify any misconfigurations in the the helm charts




