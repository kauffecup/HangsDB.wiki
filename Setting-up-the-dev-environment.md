#Setting up the Dev Environment

##Step 1

Clone this repo

        cd theparentfolder/ofwhereveryouwantthis/onyourcomputer
        git clone https://github.com/kauffecup/HangsDB.git

Now you need to make sure the directory HangsDB/app/public/js exists. This is where `browserify` will be putting the bundle. Because we are not source controlling the bundle, this directory will not be created on your filesystem.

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

###Installing Node Globals

There are three "globals" we need to run the app. "Globals" are node modules you can run from the command line. Specifically the ones we're going to use are:

  - Forever.js is what we're using to run the app. It will automatically restart the node server if it detects a file change or detects that the app has crashed. This makes developing locally super easy!
  - Browserify.js builds everything needed by the client in to one js file located in app/public/js/bundle.js (this includes dependencies).
  - Watchify.js watches everything loaded in by app/client/main.js and when changes to those files are made it re-browserifys it.
  - Uglify-js gets piped the output of browserify's bundle.js and minifies it.

Once node is installed, all you need to do is run:

        npm install -g forever
        npm install -g browserify
        npm install -g watchify
        npm install -g uglify-js

##Step 3

Update dependencies in the app

        cd HangsDB/app
        npm install

We're mainting packages.json which references all of the node modules that we're using as dependencies. Running `npm install` in the app folder downloads all of these bad bois and puts them in the `app/node_modules` folder. We are not source controlling these.

##Step 4

Party.

Now we're ready to run the application locally! cd in to the app folder and run this command:

        npm run build
        npm run start

or

        npm run debug

This will boot up a node server running on port 3000. To test it out, go to 127.0.0.1:3000 and make sure things are lookin good. If you want to get fancy you can update your hosts file so that you don't have to use that IP, but it doesn't really matter!

Running `build` and `start` will load all the js files in the minified browserified bundle. Running `debug` will load them all in as separate files allowing you to use the browser's debugger to step through code much easier. `debug` also starts up `watchify` so that as you save changes to the code it automatically re-builds it. This way you dont have to run `stop` an `build` and `start` after every change.

To stop the server use:

        npm run stop

#Optional Steps

##Install nginx

If you truly want your dev environment to reflect what's going down on the real server, you should install nginx. We are only using it to redirect listening on port 80 to port 3000 where the node server is running. Maybe one day I'll write some documentation here on the server config! Until then here's a link on how to set up nginx + php and pnginx + phpmyadmin

https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-14-04

https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-with-nginx-on-an-ubuntu-14-04-server

the config file can be found at /etc/nginx/sites-available/hangsbox.com
