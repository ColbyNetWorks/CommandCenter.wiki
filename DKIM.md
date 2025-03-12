Office365
1. Office 365 rotates between 2 Keys and uses "Selector1" and "Selector2" as your selector names.
Nomenclature of the CNAME Host:

Host:
```powershell 
Selector1._domainkey.<yourdomain will autoappend to the end of the host>
Selector2._domainkey.<yourdomain will autoappend to the end of the host>
```
Value:
Your domain that follows .onmicrosoft.com is referred to as the "initial domain" and is used in the value of the record
If you are using office 365 your vlaue will looksimilar  to your domains mx record. 
```powershell
if mx= customdomain-com.mail.protection.outlook.com
then = selector1-customdomain-com._domainkey.initialdomain.onmicrosoft.com

selector1-customdomain-com._domainkey.initialdomain.onmicrosoft.com
selector2-customdomain-com._domainkey.initialdomain.onmicrosoft.com
```

Example#:
Initial Domain: initialdomain.onmicrosoft.com
Custom Domain: exampledomain.com

Cname1:
```powershell
Host: selector1._domainkey.exampledomain.com
Value: selector1-exampledomain-com._domainkey.initialdomain.onmicrosoft.com
```
Cname2:
```powershell
Host: selector2._domainkey.exampledomain.com
Value: selector2-exampledomain-com._domainkey.initialdomain.onmicrosoft.com
```


2. Once the records have been created, go to Office 365 admin center, then Exchange console

Navigate to Protection > DKIM > select your domain > Enable

1. You can create your own DKIM record, I prefer this generator

https://tools.socketlabs.com/dkim/generator

Enter your selector, it can be anything you want but make sure the selector is meaningful, you can use the vendor you are giving the private key to as your selector. 
```powershell
TXT Record: 
Host: pelican._domainkey.domain.com

Value: "v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAtX757Bw4PNRmKL8CUZYJqbd5Kc[WwWMAvOndBk+Ao7B+p0sEl7XKG3J1oEAnAUNuj2Wms+vlmxde0nIpjdY7EbIvBvcFc5wQ76YmDt+2BQqc1K8fqsBbxOWHgR7GJRPXwRvQCerNiUbyVhOUpnfMB](https://shing-digital-inc.itglue.com/4785317/docs/WwWMAvOndBk+Ao7B+p0sEl7XKG3J1oEAnAUNuj2Wms+vlmxde0nIpjdY7EbIvBvcFc5wQ76YmDt+2BQqc1K8fqsBbxOWHgR7GJRPXwRvQCerNiUbyVhOUpnfMB)/6tWK1eQnRQ3Eowtqbj2mqVImbUGMuBZpj4yJpgz+qyZObXol7htT6nBZuiCvqK3IrmsBncEqHijkwBldeRM9M3Q4aNt66WXebWATm1GpOtKXeqW8nh3HH9Bg0pd4HY3mI/wF84N5um9opriT+Z48IMTjx41YiA6vkeCET88Q/ty8/lqtJYwo8u3CQIDAQAB"
```
Private Key: Install on any server that will be sending email on behalf of that domain.