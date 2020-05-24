### Demo:
- Verify Dockerfile used ```php:7.2-apache``` as base image
- Verify Dockerfile copies the content from correct folder ```/content/``` into ```/var/www/html/```
- Verify correct files (index.html, ...) are in ```/content/```
- Rebuild docker image: ```docker build -t res/apache_php .```
- Make sure no container runs on desired port: ```docker ps``` 
    - If the desired port is used, ```docker kill mon_container```
- Run the container in background mode: ```docker run -d -p 9090:80 res/apache_php```
- Access the content from a browser at: ```127.0.0.1:9090``` on Windows