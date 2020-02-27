```
# redirect all non https trafic to https://www.(domain)
server {
    listen 80;
    listen [::]:80;
    server_name <www.server_name> <server_name>;
    return 301 https://www.<server_name>$request_uri;
}
#redirect ssl  non www to www.(domain)
server {
    server_name <server_name>;
    listen [::]:443 ssl;
    listen 443 ssl;
    ssl_certificate /etc/letsencrypt/live/<server_name>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<server_name>/privkey.pem;
    include snippets/ssl-params.conf;
    return 301 https://www.<server_name>.nl$request_uri;
}
server {
    server_name www.<server_name>

    listen [::]:443 ssl;
    listen 443 ssl;
    ssl_certificate /etc/letsencrypt/live/<server_name>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<server_name>/privkey.pem;

    include snippets/ssl-params.conf;

    location / {
	client_max_body_size 30M;
	proxy_pass http://localhost:8080;
	proxy_set_header Host $host;
	proxy_set_header X-Forwarded-Server $host;
	proxy_set_header X-Real-IP $remote_addr;
	proxy_set_header X-Real-Scheme $scheme;
	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

	# some extra headers
	add_header  X-Robots-Tag "noindex, nofollow, nosnippet, noarchive";
	add_header Access-Control-Allow-Origin '*';
	add_header Access-Control-Allow-Headers "Origin, X-Requested-With, Content-Type, Accept";
    }
}