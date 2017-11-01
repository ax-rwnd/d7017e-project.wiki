# I just want it to work
The git repository contains a self-signed certificate and private key under `Backend/encryption`. Just copy them and remove the `.default` suffix and it should work.

# I want to generate my own cert
Decide where you want to place the certificate.

```$ cd encryption```

Generate a new private key and create a certificate signing request `server.csr`.

```$ openssl req -new -newkey rsa:2048 -nodes -out server.csr -keyout private.key```

Follow on-screen prompts. 'Common name' should be set to your domain, i.e. if want users to connect to `https://myserver.example.com`, common name should be `myserver.example.com`. I left the other fields blank using `.`.
Sign `server.csr` 

```$ openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt```

## Useful links
* [nodejs + express](https://www.whatsthatlambda.com/nodejs/creating-an-https-server-with-nodejs-and-express)
* [cert generation](https://www.akadia.com/services/ssh_test_certificate.html)

# I want to use [some other CA]
Figure it out yourself and then fill in details here.