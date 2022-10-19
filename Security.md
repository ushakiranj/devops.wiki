## RSA Encryption

An user can send data to the webserver/owner by encrypting the data with public key of the webserver/owner, which in turn is decrypted by owner using private key of the owner. Similarly, for webserver to communicate encrypted data to user client, data need to be encrypted with public key of client, so the data can be decrypted by clients private key. This, need for RSA key pairs on both sides of the communication makes, this encryption mechanism obsolete for HTTPs communications.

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

# Certificates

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

Certificate -> Hash -> Encrypt the hash using private key


## SSL/TLS

Certificates are independent of encryption protocol (i..e, SSL, TLS) used. This protocol for encryption is configured to web server.

While HTTPs, TLS is used for encryption **instead RSA** and recommended HTTPS encryption protocol is TLS 1.2/TLS 1.3.





