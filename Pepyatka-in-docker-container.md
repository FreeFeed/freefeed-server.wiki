Running pepyatka-server in docker container
-------------------------------------------
    docker build -t pepyatka-server .
    docker run -d -p 6379:6379 --name redis redis
Copy config/environments/development.js to config/environments/docker.js and replace 'localhost' to 'redis' in config.redis section, then

    docker run -v $(pwd)/config/environments/docker.js:/pepyatka/config/environments/development.js \
       --link redis:redis \
       -p 3000:3000 pepyatka-server
