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
  * VPN