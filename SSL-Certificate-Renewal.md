SSLCertificate Renewal

1. Open IIS
2. Create CRS 
* Common name: *.domain.com
* Organization: Contoso 
* Organizational Unit: IT
* City/Locality: Calgary
* Province: AB
* Country: CA

_Export to Microsoft RSA 2048 bit length_

_This creates a .txt file_

3. Send to CA and they send back CRT
4. Import Cert to IIS
5. Bind Cert to HTTPS & update services with new PFX on Remote Connections in Server Manager
5. Export .pfx from IIS (create a password)
5. Install Digicert and export Private Key (Key File)
6. Run OpenSSL and use command openssl pkcs12 -in file.pfx -nocerts -out newfile.pem -nodes
7. Move .pem, .key, crt. to Files on linux and update files mentioned (/etc/httpsd/config.d/ssl.conf & vhost)
8. Restart web service systemctl restart httpd
9. Install Certs on Canspace and add private key (CRT value/Key value)