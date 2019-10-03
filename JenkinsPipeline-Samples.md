![IdealJenkinsPipeline](https://github.com/rajendrapenumalli/JenkinsNotes/blob/master/IdealJenkinsPipeline.png)

What is Build automation?
1. Build automation is the process of automating the creation of a software build and the associated processes including: 
  * compiling computer source code into binary code, 
  * packaging binary code, 
  * and running automated tests

### Build Stages you might have:
* Pull code from the repository
* Build your project
* Deploy your application
* Perform functional tests
* Perform performance tests

### Elaborated Stages might have:
* Pull code from the repository (SCM)
* Build your project
  * **Compiling** (Source code into binary code)
  * **Packaging** (Binary Code)
* Run security checks for dependencies
* Run Unit Test
* Run Static Code Analysis
* Deploy your application
* Run Perform functional tests
* Run Perform performance tests

### Standard Build Process
* Fetching the code from the source control repository
* Compile the code and check the dependencies/modules
* Run the automated unit tests
* Link the libraries, code, files, etc accordingly.
* Once successfully passed, Build the artifacts and store them.
* Archive the build logs.
* Send the notification mails

### References
* https://medium.com/edureka/jenkins-pipeline-tutorial-continuous-delivery-75a86936bc92
* https://medium.com/edureka/ci-cd-pipeline-5508227b19ca
* https://dzone.com/articles/how-to-use-the-jenkins-declarative-pipeline
* https://dzone.com/articles/how-to-use-the-jenkins-scripted-pipeline
* https://medium.com/@maxy_ermayank/pipeline-as-a-code-using-jenkins-2-aa872c6ecdce