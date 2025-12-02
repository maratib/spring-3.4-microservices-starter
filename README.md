# Microservices from Scratch

Spring Boot version: 3.4.12

### Access

```bash
mvn clean install
```

```bash
Eureka Client: http://localhost:8761/
Direct API access:  curl http://localhost:7001/api/v1/auth/login
Gateway API access: curl http://localhost:8080/api/v1/auth/login

```

### Create parent maven module

<details>
<summary>pom.xml</summary>

```xml

<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.12</version>
        <relativePath /> <!-- lookup parent from repository -->
    </parent>
    <groupId>com.mak</groupId>
    <artifactId>mak</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>
    <name>mak</name>
    <description>Demo project for Spring Boot Microservices</description>

    <modules>
        <module>common</module>
        <module>config</module>
        <module>gateway</module>
        <module>discovery</module>
        <module>auth</module>
    </modules>

    <properties>
        <java.version>21</java.version>
        <spring-cloud.version>2024.0.0</spring-cloud.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>${spring-cloud.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

</project>
```

</details>
