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

# Getting EBICS connection params
In order to connect to your bank you will need EBICS some parameters.

## For production connections
  1. Contact your bank and request EBICS access, they will provide you with contract.
  2. Your bank might ask for your IP address (in order allow requests from this IP address).
  3. Your bank provide you with:
     - List of supported EBICS versions
     - EBICS bank parameters (`URL`, `HOSTID`, list of EBICS order types)
       - eg [EBICS parameters for Zürcher Kantonalbank](https://www.zkb.ch/media/dok/efinance/ebics-verbindungsparameter.pdf) (in German) 
     - They create for you `EBICS partner id` and `EBICS user id`.

## For testing purposes only 
  1. Search ISO 20022 Test platforms of any bank you want to test EBICS with, eg [ISO 20022 test platform for Zürcher Kantonalbank ](https://testplattform.zkb.ch/)
  2. Register there, find your EBICS parameters (supported EBICS versions, `URL`, `HOSTID`, `EBICS partner id` and `EBICS user id`)
  3. Put the parameters in the `ebics.txt` properties file


# Usage

## Login

Open the web app from you browser, depending on configuration

[https://localhost/EbicsWebClient/](https://localhost/EbicsWebClient/)

The login page should appear, enter credentials (by default admin/pass)

## Register the Bank

1. Go to Banks / Add Bank
2. Provide the `EBICS URL` and `HOSTID` of you bank (from previous steps)
3. Add

## Create the Bank connection

1. Go to Bank connections / Add bank connection
2. Select the Bank you've created in previous step
3. Provide the `EBICS partner ID`, `EBICS user ID` (from previous steps)
4. Add

## Initialise the Bank connection

1. For the created bank connection above, click 'Initialise'
2. Complete the steps of initialisation wizard
[[images/initialisation.png]]

## Use the Bank connection
### Uploading files

1. Go to 'Simple file upload'
2. Select initialised bank connection from previous steps
3. Select the desired order type (they are automatically loaded from your bank)
4. Drag&Drop or open the prepared file 
5. Upload

[[images/upload.png]]

### Downloading files
1. Go to 'Download'
2. Select initialised bank connection from previous steps
3. Select the desired order type (they are automatically loaded from your bank)
5. Download

[[images/download.png]]

