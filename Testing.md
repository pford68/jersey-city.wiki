## Testing Frameworks
Testing frameworks for Jersey include the Jersey Testing Framework and RestAssured, though the latter (at least) is not restricted to Jersey.  The Jersey Testing Framework appears to offer several test containers, some of which allow you to run tests either in an embedded server or in a server-like environment.  

## Integration Testing
### Separating Integration Tests from Unit Tests
TBD

### Using An Embedded Server
RestAssured does not offer an embedded server for automated integrated testing.  But Gradle does through the native Jetty Plugin.  

```gradle
import org.gradle.api.plugins.jetty.internal.Monitor 

...

project(':city-service'){
    apply plugin: 'war'
    apply plugin: 'jetty' // The embedded server
    apply plugin: 'idea'  // Needed in order to help IntelliJ understand custom configurations.

    // Jetty settings
    httpPort = 8080
    stopPort = 9080
    stopKey = "stopKey"

    def restAssuredVersion = '2.8.0'

    /*
    Since we are moving the integration tests to their own directory, /src/integration-test/java,
    we need to configure a new sourceSet pointing to that directory.
    */
    sourceSets {
        integrationTest {
            java {
                compileClasspath += main.output + test.output
                runtimeClasspath += main.output + test.output
                srcDir file('src/integration-test/java')
            }
            resources.srcDir file('src/integration-test/resources')
        }
    }

    // These configurations were created automatically be the sourceSet above.
    configurations {
        integrationTestCompile.extendsFrom testCompile
        integrationTestRuntime.extendsFrom testRuntime
    }


    dependencies {
        compile "org.glassfish.jersey.containers:jersey-container-servlet:$jerseyVersion"
        compile "org.glassfish.jersey.media:jersey-media-json-jackson1:$jerseyVersion"
        integrationTestCompile "com.jayway.restassured:rest-assured:$restAssuredVersion"
        integrationTestCompile "com.jayway.restassured:json-path:$restAssuredVersion"
    }

    /*
    This tells IntelliJ that the new integrationTestCompile configuration belongs on the classpath,
    and dependencies marked with integrationTestCompile should be fetched.  Without this, IntelliJ's
    Gradle plugin will not fetch those dependencies, and IntelliJ will indicate errors in the classes
    that have them.
    */
    idea {
        module {
            scopes.TEST.plus += [ configurations.integrationTestCompile ]
        }
    }

    // See https://issues.gradle.org/browse/GRADLE-2263 (the bug report and workaround)
    // and https://github.com/robertjchristian/service-nucleus/blob/master/service-implementation/build.gradle
    // The latter is a use case in which the workaround was applied.
    [jettyRun, jettyRunWar]*.doLast {
        /**
         * THIS IS A WORKAROUND! THE CURRENT VERSION OF THIS TASK DOESN'T START A WATCHER IN DAEMON MODE
         *
         * If starting the monitor fails, it may be because the jetty task was updated to fix this issue
         * When that happens, we shouldn't need the custom task any more
         *
         * Copied From: AbstractJettyRunTask
         */
        if (getStopPort() != null && getStopPort() > 0 && getStopKey() != null) {
            Monitor monitor = new Monitor(getStopPort(), getStopKey(), server.getProxiedObject());
            monitor.start();
        }
    }

    task integrationTest(type: Test) {
        // Before running the tests we start the server.
        doFirst {
            println "Starting integration tests..."

            [jettyRun, jettyRunWar]*.with {
                // The server must be started in daemon mode.  Otherwise the build will hang.
                // However, this also necessitates the daemon/jettyStop workaround referenced above.
                daemon = true  
            }
            jettyRun.execute()
        }
        // Stop the server after the tests are complete.
        doLast {
            jettyStop.execute()
            println "Finished integration tests"
        }

        testClassesDir = sourceSets.integrationTest.output.classesDir
        classpath = sourceSets.integrationTest.runtimeClasspath
        // Ensures that integration tests are always run when invoked, regardless of whether changes were made.
        outputs.upToDateWhen { false }
    }


    //Ensure that the check task fails the build if there are failing integration tests.
    check.dependsOn integrationTest
    //Ensure that our unit tests are run before our integration tests
    integrationTest.mustRunAfter test


    // Sends the integration test results to there own directory, or else they'll overwrite unit test reports.
    tasks.withType(Test) {
        reports.html.destination = file("${reporting.baseDir}/${name}")
    }

}
```

### Using RestAssured with JUnit
One gotcha is that the full service URL needs to be specified.  That is not necessarily clear from some examples online.  It can be done a couple of different ways:  either in every call to the service, or by specifying the base URL (including the context) in RestAssured.baseURI and the base REST path (the part from the servlet mapping in web.xml) in RestAssured.basePath. You can specify those in the ``@Before`` method as shown below:

```java
package com.macedon.almagest.service.rest;

import com.jayway.restassured.RestAssured;

import static com.jayway.restassured.RestAssured.expect;

import com.jayway.restassured.http.ContentType;
import org.junit.Before;
import org.junit.Test;

public class TodoResourceIT {

    @Before
    public void setUp() {
        RestAssured.baseURI = "http://localhost:8080/almagest-service";
        RestAssured.basePath = "/rest";
    }

    @Test
    public void getOne() {
        expect().statusCode(200)
                .contentType(ContentType.JSON)
                .when()
                .get("/todo");
    }
}
```

To use RestAssured, you need to add the following dependencies, at least, to your build file:

```gradle
def restAssuredVersion = '2.8.0'
...
testCompile "com.jayway.restassured:rest-assured:$restAssuredVersion"
testCompile "com.jayway.restassured:json-path:$restAssuredVersion"
```
The JSONPath dependency is used to walk the JSON tree, as in Spring's testing framework.

## References
* https://www.safaribooksonline.com/blog/2013/08/22/gradle-test-organization/

### Separating Integration and unit tests
* http://zeroturnaround.com/rebellabs/the-correct-way-to-use-integration-tests-in-your-build-process/
* https://www.safaribooksonline.com/blog/2013/08/22/gradle-test-organization/

### Embedded Server in a Gradle file
* http://www.petrikainulainen.net/programming/gradle/getting-started-with-gradle-integration-testing/
* http://rominirani.com/2014/08/12/gradle-tutorial-part-4-java-web-applications/
* http://blog.james-carr.org/2011/12/06/gradle-tip-startstop-embedded-jetty-for-system-tests/
* http://www.notsocomplex.com/2015/04/mrforms/how-to-run-integration-tests-with-gradle/

### Running Tests from a Gradle file
* http://www.petrikainulainen.net/programming/gradle/getting-started-with-gradle-integration-testing/
* http://stackoverflow.com/questions/30785939/gradle-build-not-skipping-always-invoking-integration-test
* http://stackoverflow.com/questions/12675080/how-to-cleanly-separate-two-instances-of-the-test-task-in-a-gradle-build/19251645#19251645

### Jetty Daemon Workaround
https://issues.gradle.org/browse/GRADLE-2263
#### Bug reports
* https://discuss.gradle.org/t/jetty-plugin-jettystop-in-daemon-mode/12771
* https://discuss.gradle.org/t/how-to-run-integration-tests-with-jetty-plugin/5962

### IDEA Issues
* https://discuss.gradle.org/t/intellij-dependencies-not-appearing-with-custom-configuration/5757