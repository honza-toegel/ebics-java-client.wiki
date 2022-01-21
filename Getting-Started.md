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
If the login page doesn't appear, etc.. check the [[Installation Manual|Installation-Manual]]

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

