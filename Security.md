## RSA Encryption

An user can send data to the webserver/owner by encrypting the data with public key of the webserver/owner, which in turn is decrypted by owner using private key of the owner. Similarly, webserver can send data to client encrypted with public key of client, so the data can be decrypted by client's private key. This, need for RSA key pairs on both sides of the communication makes, this encryption mechanism obsolete for HTTPs communications.

![image](https://user-images.githubusercontent.com/65536784/196698686-8a4cec3b-2b5c-4157-8741-c65fb025fd73.png)

## RSA Key Pair Generation
**RSA private key:**
***
       openssl genrsa

**Encrypted RSA private key:**
***       
       openssl genrsa -aes256

**Encrypted RSA private key to a file:**

**Note:** pem is a file extension, used to store certificates or public/private key pair.
***
       openssl genrsa -aes256 -out private.pem

**Public key from an encrypted pem file:**
***
       openssl rsa -in private.pem -outform PEM -pubout -out public.pem

## Certificates

Certificates are used to establish trust between webserver and web browser. This trust is due to the root certificates on every operating system. Since the root certificates are trusted by OS, intermediate certificates signed by root certificates public key are trusted too. 
    
Chain of trust between root, intermediate and end user certificate is due to certificate signing process.

1. Root CA is always a self signed certificate.
2. Intermediate CA is signed by root CA using root CA private key. 
3. End user CA is signed by intermediate CA. So, intermediate CA private key (which can't be shared) is needed to do this. 
   Due to this, we generate CSR and upload it to intermediate CA to sign from intermediate CA server and generate the certificate. 
    
When a HTTPs request is sent, webserver will send end user certificate (i..e, domain specific) and intermediate CA certificate to the browser. 
Once the certificates are available to the browser, the verification process starts at the client.

Since, the end user certificate is signed by the intermediate certificate private key. And based on the issuer information of end user certificate and owner information of intermediate certificate, browser verify the signature using public key extracted from intermediate certificate. 

## Certificate Signing

Certificate -> Hash -> Encrypt the hash using RSA private key

## Certificate Generation:

Free Certificates can be generated using letsencrypt CA. However, these certificates are valid only for 3 months and these are just domain validated certificates. If we want longer valid certificates, we need to go with paid certification authority like Godaddy etc.

## Certbot

Certbot allows to renew letsencrypt certificates automatedly based on validity of the certificates.

**Installation:**
https://certbot.eff.org/instructions?ws=nginx&os=ubuntubionic

Certbot is installed to /etc/letsencrypt and live certificates are placed under /etc/letsencrypt/live/<domain-name>. Similarly, certificate renewal configuration is placed under /etc/letsencrypt/renewal/<domain-name>.conf

Auto renewal at 30 days prior to certificate expiry is handled via cron job /etc/cron.d/certbot . 

## TLS

Certificates are independent of encryption protocol (i..e, SSL, TLS) used. 

TLS is used as encryption protocol for HTTPS communication instead RSA. 

**Note:** Recommended HTTPS encryption protocol is TLS 1.2/TLS 1.3. Always, encryption protocol is configured to the web server.

When TCP connection establishes between web client and web server, TLS session starts establishing as detailed below.

![image](https://user-images.githubusercontent.com/65536784/196705625-d7ae1cef-82ce-484f-b01b-34351da246ab.png)


`### Cipher Suite:`

`* Algorithm for secure key creation. Usually, Diffie Hellman algorithm.`

`* Algorithm for encryption/decryption.`

`* Hashing protocol i..,e SHA / MD5`

**TLS Communication Between Web browser and Web Server:**

1. Web browser sends list of Cipher suites supported on web browser to web server.
2. Web server chooses one of the cipher suites provided and confirms the web browser.
3. Web server also sends end user and intermediate certificates to the web browser, which are validated/authenticated on web browser.
5. Using Diffie Hellman algorithm, same symmetric secret keys can be created on insecure public connections both on web browser and web server. So, encrypted data exchange can start between web browser and server.
 



