### Some links used when setting up servers

* [Create new users, handle root privileges, add ssh keys](https://www.linode.com/docs/security/securing-your-server)
* [Disable root login and ssh password authentication](https://wiki.centos.org/HowTos/Network/SecuringSSH) (step 2 and 7)
* [Fail2ban](https://www.linode.com/docs/security/using-fail2ban-for-security) for protection against ssh attacks
* [How to PostgreSQL](https://www.linode.com/docs/databases/postgresql/how-to-install-postgresql-relational-databases-on-centos-7) (includes nice quick guide on how to work with psql)
* How to nginx:
  * [Installing](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-centos-7)
  * [Configuring](https://www.linode.com/docs/web-servers/nginx/how-to-configure-nginx/)
  * Both our servers use SSL, and nginx (the webserver) is set up as a http/https reverse proxy to redirect http requests to https. [Nice explanation (with images!) of how a reverse proxy works](https://discuss.pivotal.io/hc/en-us/articles/115002797967-Purpose-of-the-X-Forwarded-Proto-HTTP-Header) and what the purpose of the X-Forwarded-Proto http header is.
* [Install Certbot](https://certbot.eff.org/docs/using.html#nginx) and use it to generate and [automatically renew](https://certbot.eff.org/docs/using.html#nginx) SSL certificates from Let's Encrypt.
  
