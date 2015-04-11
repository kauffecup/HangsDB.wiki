#Setting up the Dev Environment

##Step 1

Clone this repo

    cd theparentfolder/ofwhereveryouwantthis/onyourcomputer
    git clone https://github.com/kauffecup/HangsDB.git

##Step 2

Install node, forever, and gulp globally. This means that it adds the correct binaries to your system's path so that you can run commands from the terminal.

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

There are two (optionally three) "globals" we need to run the app. "Globals" are node modules you can run from the command line. Specifically the ones we're going to use are:

  - [Gulp](http://gulpjs.com/) is what we'll be using for different builds and to automate certain things.
  - Forever.js is what we're using to run the app in production. It will automatically restart the node server if it detects a file change or detects that the app has crashed.
  - [Node Inspector](https://github.com/node-inspector/node-inspector) is what you want to use if you're developing server codez. Kicking off the app with `npm-debug ./bin/www` links the chrome dev tools to the server code. The chrome dev tools are awesome.

Once node is installed, all you need to do is run:

    npm install -g forever
    npm install -g gulp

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

If you truly want your dev environment to reflect what's going down on the real server, you can setup nginx and MySQL a la [here](./Server-Setup)