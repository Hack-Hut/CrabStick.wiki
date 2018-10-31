# Filter evasion techniques
During a pen-test a successful payload can be intercepted by many things and dropped/modified to because a dysfunctional payload. It best during a pen-test that you do not get detected while doing this. The devices that you want to avoid are.
* IDS (Intrusion detection systems)
* Firewalls 
* IPS (Intrusion prevention systems)

There are many things that CrabStick's will do to avoid detection. 
## Rate limiting
The first option available to you is rate limiting. If a huge amount of packets are being blasted (emulating a DOS attack) to a server from the same IP address this will likely be picked up by a an IDS/IPS. To stop this slow down, and smell the roses. 
```
$ python crabstick.py --url="www.example.com/vuln.php?temp=puppy.png" --rate-limit="20s"
```

The above will limit 20 requests per second. Below is the syntax 
```
--rate-limit=<n>s/m/h/d 
```
## Proxies 
Another way would be to add a proxy. If the proxy is in a white-list of IP's then this could allow for relaxed rules being enforced. Ohh and it does add a bit off anonymity
```
$ python crabstick.py --url="www.example.com/vuln.php?temp=puppy.png" --proxy="10.10.15.168:8080" 
```








