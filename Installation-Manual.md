# Web Application Installation
## Compilation

    mvn install

## Configuration
  1. Create local config directory for configuration files
  2. Export system/env variable EWC_CONFIG_HOME which is pointing to this directory
`export EWC_CONFIG_HOME=/path/to/ewc/configuration`
  3. Create config.properties in the config, see [example](config/config.properties)
  4. Create logback.xml in the config, see [example](config/logback.xml) 

# Start web application 

The spring boot application can be executed standalone (using provided tomcat), or in any container.

## Start as standalone spring boot 

    java -jar ebics-rest-api/target/ebics-rest-api-x.y.z.war

you should see as last line in console:

    INFO  [main] org.springframework.boot.StartupInfoLogger: Started EbicsRestApiApplicationKt in 11.38 seconds (JVM running for 12.251)

## Start under Apache Tomcat
Copy the created war file `java -jar ebics-rest-api/target/ebics-rest-api-x.y.z.war` under your /apache-tomcat-version/webapps/ directory. The destination filename is determining the URL. So for example:

    cp ebics-rest-api/target/ebics-rest-api-x.y.z.war .../apache-tomcat-version/webapps/EbicsWebClient.war 

will result in: `http(s)://localhost/EbicsWebClient/`

## Security considerations
### Credentials
Currently, web application support HTTP basic authentication with hardcoded credentials, see `SecurityConfiguration.configureGlobal`. If you wish to use spring boot starter, ensure use of suitable [UserDetailsService](https://www.baeldung.com/spring-security-authentication-with-a-database) which fits your security requirements.

| User name  | Password |  Role |
| --- | --- | --- |
| admin  | pass  | ADMIN (USER, GUEST)  |
| user  | pass  | USER (GUEST) |
| guest  | pass  | GUEST |

### HTTPS
Use HTTPS with trusted certificates, don't use HTTP for production setups. Based on the way of running (standalone spring boot or tomcat container) you need to adjust config.properties [spring boot HTTPS config](https://www.thomasvitale.com/https-spring-boot-ssl-certificate/) or [Apache Tomcat HTTPS](https://tomcat.apache.org/tomcat-9.0-doc/ssl-howto.html)
