#Setting up the Dev Environment

##Step 1

Clone this repo

        cd theparentfolder/ofwhereveryouwantthis/onyourcomputer
        git clone https://github.com/kauffecup/HangsDB.git

##Step 2

Install node, express, and forever globally. This means that it adds the correct binaries to your system's path so that you can run commands from the terminal.

###Installing Node.js

The Hangovers Database (Sage) is a node application. For more information on node check [this](http://nodejs.org/) out.

  - If you're on OSX the easiest way is to [install homebrew](http://brew.sh/) and then run the command `brew install node` in terminal
  - Otherwise, you've gotta install it from git via:

        git clone git://github.com/ry/node.git
        cd node
        ./configure
        make
        sudo make install

  - [Here's](http://howtonode.org/how-to-install-nodejs) more info on how to install node on different OSes

###Installing Express.js

Specifically, we're using the express framework built off of node.js

  - Once node is installed, all you need to do is run:

        npm install -g express
        npm install -g express-generator

###Installing Forever.js

Forever is what we're using to run the app. It will automatically restart the node server if it detects a file change or detects that the app has crashed. This makes developing locally super easy!

  - Once node is installed, all you need to do is run:

        npm install -g forever

##Step 3

Update dependencies in the app

        cd HangsDB/app
        npm install

We're mainting packages.json which references all of the node modules that we're using as dependencies. Running `npm install` in the app folder downloads all of these bad bois and puts them in the `app/node_modules` folder. We are not source controlling these.

##Step 4

Party.

Now we're ready to run the application locally! cd in to the app folder and run this command:

        forever start ./bin/www -w

This will boot up a node server running on port 3000. To test it out, go to 127.0.0.1:3000 and make sure things are lookin good. If you want to get fancy you can update your hosts file so that you don't have to use that IP, but it doesn't really matter!

To stop the server use:

        forever stopall

#Optional Steps

##Install nginx

If you truly want your dev environment to reflect what's going down on the real server, you should install nginx. We are only using it to redirect listening on port 80 to port 3000 where the node server is running. Maybe one day I'll write some documentation here on the server config! Until then here's a link on how to set up nginx + php and pnginx + phpmyadmin

https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-14-04

https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-with-nginx-on-an-ubuntu-14-04-server

the config file can be found at /etc/nginx/sites-available/hangsbox.com

