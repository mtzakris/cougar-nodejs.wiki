For the non interactive login implemented in the project a self signed certificate is required to link it to your betfair account.

###Create a public/private RSA key pair using openssl###
cmd to a local folder:

    $openssl genrsa -out client-2048.key 2048

###Make a custom config file for openssl to use###
create a file with the name *openssl.conf* and add:

    [ ssl_client ]
    basicConstraints = CA:FALSE
    nsCertType = client
    keyUsage = digitalSignature, keyEncipherment
    extendedKeyUsage = clientAuth

####Create a certificate signing request (CSR)###

    $openssl req -new -config openssl.cnf -key client-2048.key -out client-2048.csr

answer some random questions

###Self-sign the certificate request to create a certificate###

    $openssl x509 -req -days 365 -in client-2048.csr -signkey client-2048.key -out client-2048.crt -extfile openssl.cnf -extensions ssl_client

###Add certificate to your betfair account###

Go to: https://myaccount.betfair.com/accountdetails/mysecurity?showAPI=1 and upload the client-2048.crt file

in Automated Betting Program Access section