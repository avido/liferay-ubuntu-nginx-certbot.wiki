- Make sure dns is referring to correct ip
- create non ssl nginx config (if it doesn't exists yet) (test if it works) [ [See boilerplate](https://github.com/avido/liferay-ubuntu-nginx-certbot/wiki/Boilerplate-nginx-non-ssl) ]
- create new ssl certificate for domain: `sudo certbot --nginx -d example.com -d www.example.com`
  - certbot asks if he needs to change the nginx config.. [yes]
    - make sure certbot doesn't alter '/etc/nginx/sites-enabled/default' 
- update nginx config as certbot doesn't really do it the way we want to... [ [See boilerplate](https://github.com/avido/liferay-ubuntu-nginx-certbot/wiki/Boilerplate-nginx-ssl) ]
  - check /etc/letsencrypt/live for path to ssl certificates
- test nginx `sudo nginx -t`
- reload nginx `sudo nginx -s reload`


