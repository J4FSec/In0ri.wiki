Some web application security solutions may include followings:
* Deception Honeypot
* EDR
* Resource Monitor
* SIEM
* Antivirus
* WAF
* Threat intelligence
and we hope to include our new Defacement Monitoring system into such solutions.

![](https://i.imgur.com/ZzOhkOz.png)

With the crontab setup, the server will periodically check the URL supplied for changes and send out alerts if the specified URL has been defaced. Otherwise, with the internal Agent setup, everytime a file is modified, the Agent will notify the server with the URL where the changes happened and the same scan & alert process happens.