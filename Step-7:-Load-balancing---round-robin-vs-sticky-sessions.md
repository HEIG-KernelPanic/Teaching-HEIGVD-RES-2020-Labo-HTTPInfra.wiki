### Demo:
Start the same way as the previous step:
- Launch two static servers and two dynamic servers: ```docker run -d res/apache_php``` and ```docker run -d res/express```
- Get the IP of each of these 4 containers: ```docker inspect mon_container | grep -i ipaddr```
- Run the Reverse Proxy Server container, and pass it the corresponding IPs you just got: ```docker run --rm -d -p 8080:80 --name apache_rp -e STATIC_APP1=172.17.0.x1:80 -e STATIC_APP2=172.17.0.x2:80 -e DYNAMIC_APP1=172.17.0.y1:3000 -e DYNAMIC_APP2=172.17.0.y2:3000 res/apache_rp```
Now, the demo differs from the previous step:
- To show the use of sticky sessions on the static server nodes:
    - Execute ```docker logs my_container``` on the two static servers to show they received no requests yet
    - Connect to ```demo.res.ch:8080``` and show the logs one more time: one server will have handled all the requests,
and the other won't have received any requests, even if we refresh the page a bunch of times.
    - Using another browser, connect to ```demo.res.ch:8080``` and show the logs again: the other server will have handled the requests this time.
- To show the use of round robin on request for the dynamic server nodes:
    - Close every instance of the website on any browsers
    - Execute ```docker kill my_container1 my_container2``` on the dynamic containers and launch them again to clear the logs.
    - Re-launch two dynamic server containers (and verify their IPs are the same as before)
    - Execute ```docker logs my_container``` on the two dynamic servers to show they received no requests yet
    - Connect to ```demo.res.ch:8080``` and let the text refresh a few times (count them, it refreshes every 5 seconds).
    - Execute ```docker logs my_container``` on the two dynamic servers: they will have handled 50% of the requests each (+- 1 if an even number of requests)
