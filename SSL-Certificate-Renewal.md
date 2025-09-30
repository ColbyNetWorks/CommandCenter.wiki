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




---- USING OPEN SSL

Create Create key & CSR command:
```powershell
openssl req -newkey rsa:2048 -keyout c:\temp\ssl2025-2026.key -out "C:\Users\username\OneDrive\Domain\SSL\csr.txt" -config "C:\Users\username\OneDrive\Domain\SSL\Openssl_config_use config.conf" -nodes

```

Config file filename.config
```powershell
[ req ]
default_md = sha256
prompt = no
req_extensions = req_ext
distinguished_name = req_distinguished_name
[ req_distinguished_name ]
commonName = *.domain.ca
organizationName = Company Name
countryName = CA
stateOrProvinceName = Alberta
localityName = Calgary
[ req_ext ]
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth,clientAuth
basicConstraints=critical,CA:false
subjectAltName = @alt_names
[ alt_names ]
DNS.0 = *.domain.ca
DNS.1 = domain.ca
```
