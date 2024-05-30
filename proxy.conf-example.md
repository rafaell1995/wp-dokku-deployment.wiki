## Instructs for create `proxy.conf` in Dokku Application

Create `proxy.conf` in path `/home/dokku/<APP_NAME>/nginx.conf.d/proxy.conf` and replace the value of <APP_DOMAIN> with the application domain without https:
```nginx
# Path usado para buscar todas as requisições do site https://<APP_DOMAIN>/
location ~ ^/proxy-posts/(.*)$ {
    # Resolvedores DNS do Google
    resolver 8.8.8.8 8.8.4.4;

    # Diretivas do Proxy
    proxy_pass https://<APP_DOMAIN>/$1;
    proxy_set_header Host <APP_DOMAIN>;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    # Redefine o cabeçalho Accept-Encoding enviado pelo NGINX ao servidor upstream, removendo quaisquer valores de codificação de compressão.
    proxy_set_header Accept-Encoding "";
    proxy_ssl_server_name on;
    proxy_read_timeout 90;
    proxy_redirect off;
    
    # Cabeçalhos de Segurança
    add_header X-Content-Type-Options nosniff;
    add_header X-Frame-Options SAMEORIGIN;
    add_header X-XSS-Protection "1; mode=block";
    add_header Content-Security-Policy "
        default-src 'self'; 
        script-src 'self' 'unsafe-inline' 'unsafe-eval' https://wp-dokku-deployment.dokku.codenz.com.br/proxy-posts/ https://www.googletagmanager.com https://www.google.com https://www.gstatic.com https://www.google-analytics.com; 
        style-src 'self' 'unsafe-inline'; 
        img-src 'self' data: https://wp-dokku-deployment.dokku.codenz.com.br/proxy-posts/; 
        connect-src 'self' https://wp-dokku-deployment.dokku.codenz.com.br/proxy-posts/ https://www.google-analytics.com; 
        font-src 'self' https://wp-dokku-deployment.dokku.codenz.com.br/proxy-posts/; 
        frame-src 'self' https://www.google.com; 
        object-src 'none'; 
        base-uri 'self'; 
        form-action 'self';
    ";

    # Substituir URLs dentro de arquivos CSS
    sub_filter "url('/wp-content/" "url('/proxy-posts/wp-content/";
    sub_filter "url(/wp-content/" "url(/proxy-posts/wp-content/";
    sub_filter 'url("/wp-content/' 'url("/proxy-posts/wp-content/';

    # Substituir URLs completas nos atributos href e src
    sub_filter "https://<APP_DOMAIN>/" "https://$host/proxy-posts/";
    sub_filter 'src="/' 'src="/proxy-posts/';
    sub_filter 'href="/' 'href="/proxy-posts/';
    sub_filter "<APP_DOMAIN>" "$host/proxy-posts";

    sub_filter_once off; # Usa os filtros em todas as ocorrencias do corpo da requisição
    sub_filter_types *; # Aplica sub_filter a todos os tipos de conteúdo
    
    gzip on;
    gzip_disable "msie6";  # Desabilita gzip para versões antigas do IE
    gzip_min_length  1100;
    gzip_buffers 4 32k;
    gzip_types text/css text/javascript text/xml text/plain text/x-component application/javascript application/x-javascript application/json application/xml  application/rss+xml font/truetype application/x-font-ttf font/opentype application/vnd.ms-fontobject image/>
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level  6;
    gzip_http_version 1.1;
    
    # Cache de Resposta
    proxy_cache my_cache;
    proxy_cache_valid 200 302 10m; # Cache de 10 minutos para respostas 200 e 302
    proxy_cache_valid 404 1m; # Cache de 1 minuto para respostas 404
    add_header X-Cache-Status $upstream_cache_status;
}
```