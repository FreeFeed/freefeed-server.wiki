# THIS SECTION IS OUTDATED AND VALID ONLY FOR OLD-MASTER BRANCH

1. Update /etc/nsswitch:
2. Add realm to /etc/krb.conf
3. Update samba config
4. Join domain: net ads join -U <admin>
5. Ensure wbinfo -t returns: "checking the trust secret for domain <domain> via RPC calls succeeded."
6. Add NTLM module to httpd (or nginx) and use it as a reverse proxy.
7. Change Pepyatka "remoteUser" config option from "false" to "true".

Example configuration for httpd below:

```
LoadModule auth_ntlm_winbind_module modules/mod_auth_ntlm_winbind.so
LoadModule rewrite_module modules/mod_rewrite.so
LoadModule proxy_module modules/mod_proxy.so

<VirtualHost *:80>
  ProxyRequests off
  <Proxy *>
    Order deny,allow
    Allow from all
  </Proxy>

  <Location />
    ProxyPass http://localhost:3000/
    ProxyPassReverse http://localhost:3000/

    AuthType NTLM
    NTLMAuth on
    NTLMAuthHelper "/usr/bin/ntlm_auth --helper-protocol=squid-2.5-ntlmssp"
    NTLMBasicAuthoritative on
    AuthType NTLM
    require valid-user

    RewriteEngine On
    RewriteCond %{LA-U:REMOTE_USER} (.+)
    RewriteRule . - [E=RU:%1]
    RequestHeader set X-Remote-User "%{RU}e" env=RU
  </Location>
</VirtualHost>
```
