```
server {
	listen 80;
	listen [::]:80;
	server_name <server_name>;

	location / {
		client_max_body_size 30M;
		proxy_pass http://localhost:8080;
		proxy_set_header Host $host;
		proxy_set_header X-Forwarded-Server $host;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Real-Scheme $scheme;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		add_header  X-Robots-Tag "noindex, nofollow, nosnippet, noarchive";
		add_header Access-Control-Allow-Origin '*';
		add_header Access-Control-Allow-Headers "Origin, X-Requested-With, Content-Type, Accept";
    }
}
```