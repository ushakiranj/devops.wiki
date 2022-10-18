# Security

  * Encryption
  * Certificates

    1. To generate a RSA private key:

       `openssl genrsa`

    2. To generate an encrypted RSA private key:
       
       `openssl genrsa -aes256`

    3. To generate an encrypted RSA private key to a file:

       `openssl genrsa -aes256 -out private.pem`

       **Note:** pem is a file extension, used to store certificates or private key. 
  * VPN