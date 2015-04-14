#Server Config

##Mysql
Make sure you're all set up with [installing the LEMP stack](https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-14-04) (more info on nginx found after this section)

###Give remote access to the database

From /etc/mysql/my.cnf, comment out bind-address so it looks like:

    # Instead of skip-networking the default is now to listen only on
    # localhost which is more compatible and is not less secure.
    # bind-address          = 127.0.0.1

This allows remote connections to connect. Once this is done, give the root user remote access on all IPs by doing:

    mysql -u root
    mysql> GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'root';
    mysql> FLUSH PRIVELEGES;

##nginx

Install nginx:

    sudo apt-get update
    sudo apt-get install nginx

In Ubuntu 14.04, by default, Nginx automatically starts when it is installed. But if you're on OS X or something to start you need to:

    sudo nginx

You should see a welcome message if you go to `http://server_domain_name_or_IP`.

Now you go to `/etc/nginx/sites-enabled/` and set up a config file for the server. You can name this whatever, but typical conventions are something like `blank.com`. Feel free to delete whatever default file is in that folder. If you look at `/etc/nginx/nginx.conf` you'll see `include /etc/nginx/sites-enabled/*;` meaning that it pulls everything in from the `sites-enabled` directory. A fancy convention is to have multiple site configs in '/sites-available/' and to use symlinks to connect those to `/sites-enabled/`. In this case we're only using this for one site/config so it's pretty ok to just put the file in `/sites-enabled/` directly.

The nginx config file isn't source controlled... so here's what's going down:

  * Configure the node traffic (on port 3000) as upstream of `app_hangsbox` (you can name this whatever you want).
  * Set up a `proxy_pass` with `app_hangsbox` (or whatever you named it)
  * Make sure that the headers get passed to mysql
  * Make sure that phpmyadmin gets along with node

Here's the file:

    # the IP the node server is running
    upstream app_hangsbox {
      server 127.0.0.1:3000;
    }

    # the nginx server instance
    server {
      listen 80;
      server_name db.hangovers.com 104.131.180.221;
      access_log /var/log/nginx/hangsbox.log;
      client_max_body_size 200M;

      # allow php index files to be served when a directory is requested
      root /usr/share/nginx/html;
      index index.php index.html index.html;

      # pass the request to the node.js server with the correct headers
      # much more can be added later
      location / {
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_set_header X-NginX-Proxy true;

        proxy_pass http://app_hangsbox/;
        proxy_redirect off;
      }

      # make sure phpmyadmin doesnt get proxied to node
      location /phpmyadmin {
        allow 127.0.0.1;
      }

      # error processing routines needed for phpmyadmin
      error_page 404 /404.html;
      error_page 500 502 503 504 /50x.html;
      location = /50x.html {
        root /usr/share/nginx/html;
      }

      # don't pass bad requests to php processor
      location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass unix:/var/run/php5-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
      }
    }

Here's some more info on installing nginx
  * [how to install nginx](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-14-04-lts)
  * [more nginx configuration](https://www.digitalocean.com/community/tutorials/how-to-configure-the-nginx-web-server-on-a-virtual-private-server)
  * [configuring nginx with phpmyadmin](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-with-nginx-on-an-ubuntu-14-04-server)