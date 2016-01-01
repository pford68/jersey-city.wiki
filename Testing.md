## Testing Frameworks
Testing frameworks for Jersey include the Jersey Testing Framework and RestAssured, though the latter (at least) is not restricted to Jersey.  The Jersey Testing Framework appears to offer several test containers, some of which allow you to run tests either in an embedded server or in a server-like environment.  

## Integration Testing
RestAssured does not offer an embedded server for automated integrated testing.  But Gradle does through the native Jetty Plugin.

### Using Gradle with an embedded server
1. Apply the Jetty plugin 
1. Separate unit tests from integration tests, moving the latter to a separate directory (e.g., /src/integration-test/java).
  * This is a best practice to prevent integration tests, which can be slow, from interfering with unit testing (which should be quick and easy) in development.
1. Then create a new sourceSet (thus you need the Java plugin) pointing at the new directory.

  ```gradle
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
  ```
  * Note that doing so automatically creates two configurations based on the name of the sourceSet:  integrationTestCompile and integrationTestRuntime.
1. However, the new configurations still need to be configured in a Configuration block in order to be useful in dependencies blocks:

```gradle
  configurations {
        integrationTestCompile.extendsFrom testCompile
        integrationTestRuntime.extendsFrom testRuntime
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
