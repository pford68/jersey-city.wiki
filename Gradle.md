## Sample Build File

```gradle
group 'com.macedon.almagest'
version '1.0-SNAPSHOT'

allprojects {
    apply plugin: 'java'

    sourceCompatibility = 1.5

    repositories {
        mavenCentral()
    }

    dependencies {
        testCompile group: 'junit', name: 'junit', version: '4.11'
    }
}

project(':almagest-service'){
    apply plugin: 'war'

    dependencies {
        compile 'org.glassfish.jersey.containers:jersey-container-servlet:2.22'
        compile "org.glassfish.jersey.media:jersey-media-json-jackson1:2.22"   // For serializing POJOs as JSON
    }
}
```



## References
* http://blog.denevell.org/java-jersey-jetty-rest-gradle-tutorial-setup-quick.html
* https://dragonflytechblog.wordpress.com/2015/05/20/restful-services-using-jersey-jetty-and-gradle/