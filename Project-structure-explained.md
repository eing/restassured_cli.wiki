## Project structure
This wiki explains the different directories created by CLI tool

Using the command

> $./restassured_cli -p 1.0.0 -f com.intuit.samples smallbusiness <p>
> Created project for smallbusiness service ...

### smallbusiness 
This is the root folder that would typically contain both software under test (SUT) as well as test code. You can ignore this root folder and copy 'testing' folder to your project. This root project is to demonstrate that testing folder should reside with the SUT in the same repo.

* pom.xml : do not use this pom file. This pom file allows this project to be built, tested and released in our CI environment and thus contain environment specific info and parent pom file.

### testing
This is the crux of the CLI tool.

* smallbusiness-perf-tests<p>
  This contains **component** performance tests (not e2e ecosystem performance tests). Component performance is typically owned by the scrum team for their own component performance testing with minimal or without any external dependencies. 

* smallbusiness-production-tests<p>
  * **src/main/java** : contains production tests code should be in a different module as a best practice

  * **src/main/resources** : contains testng-production.xml 
    * Properties files should reside in production folder i.e. *src/main/resources/production/**.properties

* smallbusiness-service-tests<p>
  * **src/main/java** : contains component services tests code as well as service integration tests code<p>

    * **src/main/java/.../tests/service** : contains component service tests with mocked external dependencies if any (e.g. using WireMock)<p><p>

    * **src/main/java/.../tests/serviceintegration** : contains integration tests with live external dependencies if any.

  * **src/main/resources** : contains *testng-ci.xml, testng-qa.xml, testng-e2e.xml* where testng-ci.xml contains tests to be executed in CI environment.

    * Properties files should reside under default and the environment folder, i.e.
 
       * *src/main/resources/default/**.properties : file contains default properties for test common in all environments (this is **required**)

       * *src/main/resources/ci/**.properties : file contains properties for test in CI environment.

* smallbusiness-test-library<p>
  * **src/main/java** : contains helper libraries that can be used by all tests.

* smallbusiness-test-parent-pom<p>
  * **pom.xml** : contains dependencies that apply to **all** your testing modules. Dependencies that apply to a particular test module should only be added to that module's pom.

* smallbusiness-test-runner<p>

  * **pom.xml** : allows the execution of tests **without recompilation**. This means that test artifacts are versioned and have the same version with the SUT. Test artifacts are downloaded and executed via maven profiles.