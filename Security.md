# Security

  * Encryption
  * SSL Certificates

    1. To generate a RSA private key:

       `openssl genrsa`

    2. To generate an encrypted RSA private key:
       
       `openssl genrsa -aes256`

    3. To generate an encrypted RSA private key to a file:

       `openssl genrsa -aes256 -out private.pem`

       **Note:** pem is a file extension, used to store certificates or public/private key pair.

    4. To generate public key from an encrypted pem file:
  
       `openssl rsa -in private.pem -outform PEM -pubout -out public.pem` 

  * Certificate Signing Process
    
    Certificate -> Hash -> Encrypt the hash using private key

    Chain of trust between root CA, intermediate CA and end user CA is due to certificate signing process.

    1. Root CA is always a self signed certificate.
    2. Intermediate CA is signed by root CA using root CA private key. 
    3. End user CA is signed by intermediate CA. So, intermediate CA private key (which can't be shared) is needed to do this. 
       Due to this, we generate CSR and upload it to intermediate CA to sign from intermediate CA server and generate the certificate. 

  * VPN