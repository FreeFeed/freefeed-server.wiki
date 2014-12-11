Prerequisites
-------------

- Install redis
- Install graphicsmagick (ensure jpeg and png flags are set)
- Install nodejs
- Install elasticsearch (and java as a dependency ;-)
- Install graphicsmagick library

Configuration
-------------

- Make sure to update secret token: cp ./conf/envDefault.js to
  ./conf/envLocal.js.
- Install dependencies: npm install
- Check there are no broken tests: npm test
- Run elasticsearch
- Run server: node ./index.js
- Run search daemon: node ./bin/search-daemon.js
- Run mailer daemon: node ./bin/mailer-daemon.js
- Run rss daemon: node ./bin/rss-daemon.js 1 (1 is a number of background workers)

Assets
------

This application uses AMD/RequireJS to separate files to controllers,
routers, models and templates. To bundle all of them to a single
bundle you need to install RequireJS in your system and then run: r.js
-o build.js. This will build scripts and put them to ./dist folder 
after this you need to copy ./dist/main.js and ./dist/common.js to 
./public/js.

For any additional options feel free to look into build.js file. By
default it generates two files: common.js which includes all libraries
like emberjs, handlebars, etc and main.js which is custom pepyatka
application.