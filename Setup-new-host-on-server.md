- Make sure dns is referring to correct ip
- create non ssl nginx config (`/etc/nginx/sites-available/<domain>`) (if it doesn't exists yet) (test if it works) [ [See boilerplate](https://github.com/avido/liferay-ubuntu-nginx-certbot/wiki/Boilerplate-nginx-non-ssl) ]
  - symlink the new config to enabled sites: `sudo ln -s /etc/nginx/sites-available/<domain> /etc/nginx/sites-enabled/`
  - `sudo nginx -t`
  - `sudo nginx -s reload`
- create new ssl certificate for domain: `sudo certbot --nginx -d example.com -d www.example.com`
  - certbot asks if he needs to change the nginx config.. [yes]
    - make sure certbot doesn't alter '/etc/nginx/sites-enabled/default' 
      - if it did change the default...:
        - remove the server_name part
        - remove the ssl part


- update nginx config as certbot doesn't really do it the way we want to... [ [See boilerplate](https://github.com/avido/liferay-ubuntu-nginx-certbot/wiki/Boilerplate-nginx-ssl) ]
  - check /etc/letsencrypt/live for path to ssl certificates
- test nginx `sudo nginx -t`
- reload nginx `sudo nginx -s reload`
- test all variants: 
  - `http://<domain>`
  - `http://www.<domain>`
  - `https://<domain>`
  - `https://www.<domain>`

