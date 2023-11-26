=== Part 1 : Summary ====

 1) What is Build & Deployment process.
 2) Application Environments.
 3) Why we need several environments for our application.
 4) Challenges in Manual Build & Deployment process.
 5) What is Jenkins.
 6) What is CI/CD.
===============================================================
### Realtime Application Environments:

Environment: A platform which is used to run our application.

### Application Environments
 Prod (Production environment)
 Dev (Development environment)
 QA (Testing environment)
 DEV Env: Developers will use to perform integration testing
 QA Env: Testers will use to perform Functional testing
 UAT Env: User acceptance testing (Client side team will perform application testing)
 Pilot env: It is also called as Pre-production environment (performance testing)

PROD Env: Live Environment. End users will access application running in PROD environment(End users can access the application).

Dev+Ops ===> DevOps

Development + Operations ===> DevOps

DevOps is a process which is used to collaborate development team work & operations team work. 

### Build & Deployment Process:
   1) Take latest source code from Git Hub.
   2) Compile project source code.
   3) Execute Unit Test cases.
   4) Perform Code Review using SonarQube
   5) Package the application (jar / war)
   6) Upload the build artifacts in Nexus 
   7) Deploy the application in server.

![image](https://github.com/Ramtheja0822/Jenkins-CI-CD-Notes/assets/53041307/5f058da2-9995-4375-815b-a3d088538e2f)

### Challenges in manual process:
    1) Every day we need to deploy latest code.
    2) Deploy code in multiple environments.
    3) Takes lot of time 
    4) Repeated work
    5) Error prone

To over this manual process by using Jenkins...

### What is Jenkins ###
	. Jenkins is free software.
	. Jenkins is developed using java language.
	. Jenkins is used to automate build & deployment process.
	. We can implement CI/CD using Jenkins.

### What is CI/CD ? ####
CI: Continuous Integration

CD: Continuous Delivery / Continuous Deployment

	. CI/CD is one of the trending approach in software development lifecycle.
	. CI/CD is to simplify and automate project deployment & delivery process. 

![image](https://github.com/Ramtheja0822/Jenkins-CI-CD-Notes/assets/53041307/a1a22748-c97c-4d24-a5af-7e585f484b7a)

Continuous Integration : When code changes happen it should be ready to test.
Continuous Delivery : Keep it ready for release.
Continuous Deployment : Deploy the project to production.

Note:  For production deployment, we need to take client approval.

![image](https://github.com/Ramtheja0822/Jenkins-CI-CD-Notes/assets/53041307/be7627bb-0e0d-4fa7-a60a-ac8f1367824b)

