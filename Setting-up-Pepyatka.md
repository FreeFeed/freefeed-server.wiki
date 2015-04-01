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
  ./conf/envLocal.js (master branch only).
- Install dependencies: npm install
- Check there are no broken tests: npm test
- Run elasticsearch
- Run server: node ./index.js
- Run search daemon: node ./bin/search-daemon.js (master branch only)
- Run mailer daemon: node ./bin/mailer-daemon.js (master branch only)
- Run rss daemon: node ./bin/rss-daemon.js 1 (1 is a number of background workers) (master branch only)