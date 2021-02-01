# jax-ws
本示例使用jdk11

## 一、引入依赖
* maven
```
        <dependency>
            <groupId>javax.xml.bind</groupId>
            <artifactId>jaxb-api</artifactId>
            <version>2.3.0</version>
        </dependency>
        
        <dependency>
            <groupId>com.sun.xml.ws</groupId>
            <artifactId>jaxws-ri</artifactId>
            <version>2.3.2</version>
            <type>pom</type>
        </dependency>
```
* gradle
```
buildscript {
    repositories {
        maven {
            url 'http://maven.java.net/content/repositories/staging/'
        }
    }
}

dependencies {
    compile 'javax.xml.ws:jaxws-api:2.3.1'
    compile 'com.sun.xml.ws:jaxws-rt:2.3.1'
    compile 'org.glassfish.jaxb:txw2:2.4.0-b180608.0325'
}
```