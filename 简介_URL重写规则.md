Apache规则：
`<IfModule mod_rewrite.c>

RewriteEngine on

RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^(.*)$ index.php/$1 [QSA,PT,L]
</IfModule>`
***
Nginx规则（需要配置Pathinfo）：
`location / {
    index  index.php;
    if (!-e $request_filename) { 
       rewrite  ^/(.*)$  /index.php/$1  last;
        break;
    }
}`
***
IIS ISAPI_Rewrite，修改httpd.ini添加如下内容：
`RewriteRule (.*)$ /index\.php\?s=$1 [I]`
高版本IIS，修改web.Config添加rewrite节点：
`<rewrite>
<rules>
<rule name="OrgPage" stopProcessing="true">
<match url="^(.*)$" />
<conditions logicalGrouping="MatchAll">
<add input="{HTTP_HOST}" pattern="^(.*)$" />
<add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
<add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
</conditions>
<action type="Rewrite" url="index.php/{R:1}" />
</rule>
</rules>
</rewrite>`