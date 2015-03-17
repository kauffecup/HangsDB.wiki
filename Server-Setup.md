#Server Config

##Mysql

###Give remote access to the database

From /etc/mysql/my.cnf, comment out bind-address so it looks like:

        # Instead of skip-networking the default is now to listen only on
        # localhost which is more compatible and is not less secure.
        # bind-address          = 127.0.0.1

This allows remote connections to connect. Once this is done, give the root user remote access on all IPs by doing:

        mysql -u root
        mysql> GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'root';
        mysql> FLUSH PRIVELEGES;