# Certificates

Certificates are used to establish trust between webserver and web browser. 

And, Certificates are independent of protocol (i..e, SSL, TLS) used for encryption while using HTTPS.

**Signature Process**

Certificate -> Hash -> Encrypt the hash using private key
    
Chain of trust between root CA, intermediate CA and end user CA is due to certificate signing process.

1. Root CA is always a self signed certificate.
2. Intermediate CA is signed by root CA using root CA private key. 
3. End user CA is signed by intermediate CA. So, intermediate CA private key (which can't be shared) is needed to do this. 
   Due to this, we generate CSR and upload it to intermediate CA to sign from intermediate CA server and generate the certificate. 
    
When a HTTPs request is sent, webserver will send end user certificate (i..e, domain specific) and intermediate CA certificate to the browser. 
Once the certificates are available to the browser, the verification process starts at the client.

Since, the end user CA is singed by the intermediate CA private key and based on the issuer information of end user certificate and owner 
information of intermediate CA browser verify the signature using public key extracted from intermediate CA. 

**To generate a RSA private key:**
***
       openssl genrsa

**To generate an encrypted RSA private key:**
***       
       openssl genrsa -aes256

**To generate an encrypted RSA private key to a file:**

**Note:** pem is a file extension, used to store certificates or public/private key pair.
***
       openssl genrsa -aes256 -out private.pem

**To generate public key from an encrypted pem file:**
***
       openssl rsa -in private.pem -outform PEM -pubout -out public.pem

