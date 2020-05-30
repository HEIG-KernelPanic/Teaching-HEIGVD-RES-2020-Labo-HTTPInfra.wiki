### Demo:
- Make sure no container is running
- Launch the static apache image first: ```docker run --name apache_static -d res/apache_static```
- Launch the express node image second: ```docker run --name express_dynamic -d res/express```
- Verify static is on ip 172.17.0.2 and express on 172.17.0.3: ```docker inspect mon_container | grep -i ipadress```
- Launch the reverse proxy image third: ```docker run --name apache_rp -p 8080:80 res/apache_rp```
- Verify DNS config is properly set: open ```c:\WINDOWS\system32\drivers\etc\hosts```, find ```127.0.0.1 demo.res.ch```
- Access ```demo.res.ch:8080``` and show the content is dynamically updated
- Use Developement tools to prove that AJAX requests are sent by the browser and you can show the content of th responses.
    - Console tab -> Enable ```Journaux``` and ```XHR```. XHR requests will show they use ajax and the journal will show the   answer.