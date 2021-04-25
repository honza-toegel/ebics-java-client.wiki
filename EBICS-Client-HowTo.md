## Setup:
- For production ready EBICS connections:
  1. Contact your bank to request EBICS access and sign the needed documents.
  2. They might ask for an IP address and only allow requests from this address.
  3. They usually provide you with:
     - EBICS bank parameters (URL, HOSTID, list of order types)
       - eg [EBICS parameters for Zürcher Kantonalbank ](https://www.zkb.ch/media/dok/efinance/ebics-verbindungsparameter.pdf) (in German) 
     - They create for you EBICS customer id and EBICS user id.
  4. Put those parameters in the `ebics.txt` properties file
- For testing purposes only 
  1. Search ISO 20022 Test platforms of any bank you want to test EBICS with, eg [ISO 20022 test platform for Zürcher Kantonalbank ](https://testplattform.zkb.ch/)
  2. Register there, find your EBICS parameters 
  3. Put the parameters in the `ebics.txt` properties file

## Compile the project

      mvn install

      mvn exec:java  -Dexec.mainClass=org.ebics.client.client.EbicsClient -Dexec.args="--help"

## Initialization of EBICS connection
### Send keys to your bank
Once you configured `ebics.txt` you can create the user and send the `INI` and `HIA` request.

      mvn exec:java  -Dexec.mainClass=org.ebics.client.client.EbicsClient -Dexec.args="--create"

      mvn exec:java  -Dexec.mainClass=org.ebics.client.client.EbicsClient -Dexec.args="-at INI"

      mvn exec:java  -Dexec.mainClass=org.ebics.client.client.EbicsClient -Dexec.args="-at HIA"

- For production ready EBICS connections you need to print the generated initialization letters, they are generated in text format, you can convert them to PDF if you prefer:
  - The letter are in `./client/users/<userId>/letters/`

    - recode utf-8..latin1 < A005Letter.txt | enscript  --output=-  | ps2pdf - > A005Letter.pdf
    - recode utf-8..latin1 < E002Letter.txt | enscript  --output=-  | ps2pdf - > E002Letter.pdf
    - recode utf-8..latin1 < X002Letter.txt | enscript  --output=-  | ps2pdf - > X002Letter.pdf

  - Print them and send them to your bank
### Activation of EBICS user
- For production ready EBICS connection the bank then compare the letters with the INI and HIA request you sent and activate your EBICS user.
- In case of ISO 20022 test platform login to your account and release the EBICS user yourself ("EBICS Teilnehmer freischalten")

### Downloading bank keys
After this you can send the `HPB` request to fetch the bank parameters.

    mvn exec:java  -Dexec.mainClass=org.ebics.client.client.EbicsClient -Dexec.args="-at HPB"

Then you need to compare the if the bank encryption keys from the `HPB` request match
- with the keys you see in your documents (for production connection)
- with the keys you see in your ISO 20022 test platform EBICS details page (for testing only)

## Usage (EBICS 2.4/2.5)
Now the client is ready to use, you can fetch the account statement data with a `STA` request

    mvn exec:java  -Dexec.mainClass=org.ebics.client.client.EbicsClient -Dexec.args="-ot STA -o sta.txt"

or upload the Pain.001 payment file with order type `XE2`:
you need to create input payment file first, eg [pain.001.xml](https://www.six-group.com/dam/download/banking-services/interbank-clearing/de/standardization/iso/swiss-recommendations/archives/implementation-guidelines-ct/implementation-guidelines-ct-examples.zip)
 
    mvn exec:java  -Dexec.mainClass=org.ebics.client.client.EbicsClient -Dexec.args="-ot XE2 -i pain.001.xml"

## Usage (EBICS 3.0)
Now the client is ready to use, you can fetch the account statement data with a `BTF` (Business Transaction Format):

    mvn exec:java  -Dexec.mainClass=org.ebics.client.client.EbicsClient -Dexec.args="--btf MCT::CH::mt940::: -o sta.txt"

or upload the Pain.001 payment file with `BTF` (Business Transaction Format):

    mvn exec:java  -Dexec.mainClass=org.ebics.client.client.EbicsClient -Dexec.args="--btf MCT::CH::pain.001::03:xml -i pain.001.xml"


You can always use java -cp instead of mvn:
for mac/linux:

    java -cp target/ebics-console-app-1.2-SNAPSHOT.jar:target/lib/* org.ebics.client.client.EbicsClient --xe2 -i xe2.xml

for windows:

    java -cp target/ebics-console-app-1.2-SNAPSHOT.jar;target/lib/* org.ebics.client.client.EbicsClient --xe2 -i xe2.xml

## SOCKS

If your bank allows requests only from a specific IP address (eg your server machine), it is convenient to use a SOCKS proxy so that you can send requests from your local machine during initialization / testing.

    ssh -D localhost:55555  user@yourserver

    mvn exec:java  -DsocksProxyHost=localhost -DsocksProxyPort=55555   .... 



