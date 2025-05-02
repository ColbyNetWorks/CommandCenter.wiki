Download Let’s Encrypt Client

There are many different client applications available for generating Let’s Encrypt certificates. In this tutorial, we will use win-acme client as it is a very simple, open-source and actively developed command-line application. It not only generates the certificates but also installs and renews them automatically. Download the latest version of the application on the server from its Github release page. On the release page, scroll down to find the assets and download the zip archive with the name

win-acme.v2.x.x.x.zip

Once downloaded, extract the application and move it to some safer location for future use.


Step 5: Generate Let’s Encrypt Certificates

Note: The domain which you are using must be pointed towards your IP/Web Server. Let’s Encrypt will verify it before issuing the certificates.

To generate the Let’s Encrypt certificates, simple run

wacs.exe

You may get a message from Windows Defender saying “Windows protected your PC” because we downloaded the application from the internet. Click on “More Info” link and then click on “Run Anyway” button. The application is totally safe to run as it is open

source and actively used by many people. You may also need to allow the application if any UAC(User Access Control) prompt comes.

Once the application starts, follow these simple steps.

· Press N on the initial menu to choose the option to “Create a new certificate”.

· Next, It will ask you “What kind of certificate would you like to create?”. Enter 1 to choose “Single binding of an IIS site” option.


· Now the application will retrieve the list of websites from the IIS server and display it in command prompt. You will see the site we created on step 3 listed there. Press the number shown in front of the site.

· It will now ask for your email to send you renewal notices. Provide your email address and agree to the terms and conditions.


That’s it. If your domain is pointing to your server, it will successfully generate an SSL certificate for you. It will also add a scheduled task which will automatically renew the certificate when it will be due for renewal. The application will also install the SSL certificate for you.


Now, you can access your website using HTTPS and you should see the connection is secured with a valid certificate.