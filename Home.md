# Vshost File
<br/><br/>
`<VirtualHost *:80>`<br/>
`DocumentRoot /data2/www/hq/hq/`<br/>
`ServerName dev.hq.com`<br/>
`<Directory "/data2/www/hq/hq/">`<br/>
`Options Indexes FollowSymLinks MultiViews`<br/>
`AllowOverride All`<br/>
`Order allow,deny`<br/>
`allow from all`<br/>
`</Directory>`<br/>
`ErrorLog /data2/www/hq/hq/apache.log`<br/>
`</VirtualHost>`<br/>

<br/><br/>
# Site Name<br/>
dev.hq.com