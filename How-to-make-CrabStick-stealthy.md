The default configuration of CrabStick is aimed at being more like a chainsaw than a scalpel. 
```
$ python3 crabstick.py --url="www.example.com/vuln.php?temp=puppy.png"
```
Although you can find tune CrabSticks to be much more like a scalpel
```
$ python3 crabstick.py --threads=1 --rate-limit=1m --type="GET" --filter --random-agent --proxy=127.0.0.1:9050 --url="www.example.com/vuln.php?ID=23421134&temp=puppy.png" 

```