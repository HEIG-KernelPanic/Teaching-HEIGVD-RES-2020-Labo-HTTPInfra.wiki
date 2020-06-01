### Demo:
- Launch two static servers and two dynamic servers: ```docker run -d res/apache_php``` and ```docker run -d res/express```
- Get the IP of each of these 4 containers: ```docker inspect mon_container | grep -i ipaddr```
- Run the Reverse Proxy Server container, and pass it the corresponding IPs you just got: ```docker run --rm -d -p 8080:80 --name apache_rp -e STATIC_APP1=172.17.0.x1:80 -e STATIC_APP2=172.17.0.x2:80 -e DYNAMIC_APP1=172.17.0.y1:3000 -e DYNAMIC_APP2=172.17.0.y2:3000 res/apache_rp```
- Connect to ```demo.res.ch:8080``` to load the website
- Run ```docker logs mon_container``` on each static container and show that different requests are being distributed to each of them. The balancing mode is "by request" (and not by traffic or else)