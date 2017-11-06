To run frontend with ssl on localhost without getting disconnect errors these steps needs to be done (I think, they fix the problem at least).

### Step 1 - generate certificate with 'subjectAltName'
In the project root folder there is an sslgen-file.
Type 'node ssjgen.js' in the terminal to generate certificate and key (located in the encryption folder)

### Step 2 - add the certificate to trusted root certificates
Windows:
https://technet.microsoft.com/en-us/library/cc754841(v=ws.11).aspx
Scroll down to 'Adding certificates to the Trusted Root Certification Authorities store for a local computer' and follow the steps

### Step 3 - add the certificate to the browser
Run "npm start", it runs "ng serve --ssl 1 --ssl-cert encryption/localhostserver.crt --ssl-key encryption/localhostserver.key --environment=prod".
It should say that the page is not safe, get a disconnect error and refresh the page every second or something.
Open the console in the browser and go to security and press 'view certificate'.
Go to information and then 'copy to file'. I used the 'base 64'-format, not sure if that's necessary.
Import the certificate in the settings in your browser, in chrome it is under 'advanced' and 'handle certificates'.
Import the certificate copied to file earlier in this step, not the certificate generated in step 1.
