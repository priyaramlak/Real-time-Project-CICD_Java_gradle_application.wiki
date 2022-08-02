Welcome to the Real-time-Project-CICD_Java_gradle_application wiki!

-->It is a Java based application written using spring boot frame work

Perquisites

Jenkins server, Sonarqube, Nexus and Kubernetes cluster

======================
Jenkins--Pipeline project

* Pipeline- select Pipeline script from scm
* Install sonarqube plugins
* Configure the sonarquebe server details in configure systems (Sonarqube token need to generate and add to jenkins)
* Install Docker plugins also
* Going to write Jenkins file(Groovy script)
  gradlew (The file is there in git hub)
  sh './gradlew sonarqube - This is will help to push the code to sonar qube to check the code quality
 * it should pass the quality gates rules in sonar qube and by default we will have some quality checks in sonarqube
 * It will wait for the 1 hr for the quality check and if the status is ok then it will proceed further else it will fail
 ===============================
Create Nexus private repo


