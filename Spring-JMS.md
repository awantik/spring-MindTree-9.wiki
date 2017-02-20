###Introduction
* JMS is an API that provides the facility to create, send & read messages. 
* It provides loosely coupled, reliable & asynchronous communication.
* Technique to communicate application or software components
* Used to send message from one application to another

###Two types of messaging
* Point to Point, Queue - Message is delivered to one reciver only. Queue is used for infrastruture
* Publisher-Subscriber, Topic - Messages are hold & delivered.

###Dependencies
    
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-activemq</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.activemq</groupId>
            <artifactId>activemq-broker</artifactId>
        </dependency>

        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
        </dependency>
    </dependencies>