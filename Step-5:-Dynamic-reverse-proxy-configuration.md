### Demo:
- Make sure a few static and a few dynamic server containers are running. ```docker run -d res/apache_php``` and ```docker run -d res/express```
- Get the ip of one of each: ```docker inspect mon_container | grep -i ipaddr```
- Run the Reverse Proxy Server container, and pass it the corresponding IPs you just got: ```docker run --rm -d -p 8080:80 --name apache_rp -e STATIC_APP=172.17.0.x:80 -e DYNAMIC_APP=172.17.0.y:3000 res/apache_rp```
- open ```demo.res.ch:8080``` in the browser and show some animal facts! you can also open ```demo.res.ch:8080/api/animals/``` to get the raw json array of animals