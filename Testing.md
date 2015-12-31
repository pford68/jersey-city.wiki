## Testing Frameworks
Testing frameworks for Jersey include the Jersey Testing Framework and RestAssured, though the latter (at least) is not restricted to Jersey.  The Jersey Testing Framework appears to offer several test containers, some of which allow you to run tests either in an embedded server or in a server-like environment.  RestAssured, however, does not appear to offer an embedded server unless you use the RestAssured SpringMockMvc Module.  I am not clear about whether that module is restricted to Spring MVC applications.

So far, when using RestAssured, I have had to have a server running for integration tests.  Otherwise, I received "Connection refused" errors.  With a server running, however, the tests worked very well.  

One gotcha is that the full service URL needs to be specified.  That is not necessarily clear from some examples on line.  It can be done a couple of different ways:  either in every call to the service, or by specifying the base URL (including the context) in RestAssured.baseURI and the base REST path (the part from the servlet mapping in web.xml) in RestAssured.basePath. You can specify those in the ``@Before`` method as shown below:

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
