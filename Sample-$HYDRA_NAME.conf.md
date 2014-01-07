```
   <VirtualHost *:80>
      ServerName hydradam.local
      # !!! Be sure to point DocumentRoot to 'public'!
      DocumentRoot /opt/hydradam/public         
      XSendFile on
      XSendFilePath /opt/xsendfile
      <Directory /opt/hydradam/public>
         # This relaxes Apache security settings.
         AllowOverride all
         # MultiViews must be turned off.
         Options -MultiViews
      </Directory>
   </VirtualHost>
```