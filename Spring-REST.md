##Introduction on REST
* Need of exchanging information between heterogeneous clients & server. Eg. browser to server
* Exchange information between servers. Eg. server to server.
* A server ( can be spring running on it ) exposes URLs using which anybody can communicate. 
* Different URLs are meant for exposing different communication.
* It is not a framework but just a protocol.

###Steps to invoke REST service
* Get to know the URL corresponding to the service required. For eg. to upload photo you need url to which you may upload image.
* The server needs to handle whatever is required to do the server side processing.

Spring server can be easily integrated with REST infrastructure. Server exposes REST API's using which other client's or server can talk to it. Data is predominantly passed in JSON format.

###@RestController
* The controller becomes ready now to return objects.
* The objects are now converted to json before sending to client

###Dependencies

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>com.jayway.jsonpath</groupId>
            <artifactId>json-path</artifactId>
            <scope>test</scope>
        </dependency>
     </dependencies>

* Each rest function returns an object, 