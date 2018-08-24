#up to cup num
user  root;
worker_processes  auto;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    #one worker max connections
    worker_connections  5000;
    #I/O Multiplexing
    use epoll;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;
    keepalive_requests 8192;
    server_tokens off;
    client_body_buffer_size 9126k;
    client_header_buffer_size 9126k;
    client_max_body_size 200m;
    large_client_header_buffers 4 9126k;

    client_body_timeout 10;
    client_header_timeout 20;
    send_timeout 20;

#    limit_zone slimits $binary_remote_addr 25m;
#    limit_conn slimits 196;

    proxy_connect_timeout 20;
    proxy_ignore_client_abort on;
    proxy_read_timeout 600;
    proxy_send_timeout 600;
    proxy_buffer_size 48k;
    proxy_buffers 4 128k;
    proxy_busy_buffers_size 256k;
    proxy_temp_file_write_size 256k;
    proxy_temp_path /usr/local/nginx/cache_temp/temp_dir;
    proxy_cache_path /usr/local/nginx/cache_temp/cache levels=1:2 keys_zone=cache_one:500m inactive=30m max_size=3g;

    upstream  idfs_web { 
        server 100.121.7.53:8081 weight=1  max_fails=3  fail_timeout=2s; 
        server 100.121.7.165:8081  weight=1 max_fails=3  fail_timeout=2s; 
    }

    server {
        listen        80;
        server_name   dfscdn.inhuawei.com;
        
        large_client_header_buffers 4 16k;
        client_max_body_size 300m;
        client_body_buffer_size 128k;
        proxy_connect_timeout 800;
        proxy_read_timeout 800;
        proxy_send_timeout 800;
        proxy_buffer_size 64k;
        proxy_buffers   4 32k;
        proxy_busy_buffers_size 64k;

        gzip  on;
        gzip_comp_level    5;
        gzip_min_length    2048;
        gzip_proxied       any;
        gzip_vary          on;

        gzip_types
           application/atom+xml
           application/javascript
           application/json
           application/ld+json
           application/manifest+json
           application/rss+xml
           application/vnd.geo+json
           application/vnd.ms-fontobject
           application/x-font-ttf
           application/x-web-app-manifest+json
           application/xhtml+xml
           application/xml
           font/opentype
           image/bmp
           image/svg+xml
           image/x-icon
           text/cache-manifest
           text/css
           text/plain
           text/vcard
           text/vnd.rim.location.xloc
           text/vtt
           text/x-component
           text/x-cross-domain-policy;
        location / {
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
           client_max_body_size 300m;
           proxy_read_timeout 800;
           proxy_cache cache_one;
           proxy_cache_valid 200 302 1d;  
           add_header X-Cache '$upstream_cache_status from $host';
           proxy_cache_key $host$uri$is_args$args;
           proxy_ignore_headers "Set-Cookie" "Cache-Control" "Expires";
           expires 1d;
           proxy_hide_header Cache-Control;
           proxy_hide_header Set-Cookie;
           proxy_pass   http://idfs_web;

        }
    }
}

