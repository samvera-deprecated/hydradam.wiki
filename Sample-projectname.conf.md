```
   <VirtualHost *:80>
      ServerName hydradam.local
      # !!! Be sure to point DocumentRoot to 'public'!
      DocumentRoot /opt/bawstun/public         
      XSendFile on
      XSendFilePath /opt/xsendfile
      <Directory /opt/bawstun/public>
         # This relaxes Apache security settings.
         AllowOverride all
         # MultiViews must be turned off.
         Options -MultiViews
      </Directory>
   </VirtualHost>
```