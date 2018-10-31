# Null Byte Injection 

To understand what a null byte injection is you need to know a little bit about C since PHP was written in C. 

```C
char letters[11] = "0123456789";   
```
When this line of C is compiled and executed. 11 Bytes of memory are allocated. 10 Bytes for the string and 1 Byte for a Null character (denoted as "_%00_", "_\0_", or "_0x00_"). This null byte is used to identify the end of the array in memory.

Since PHP was written in C, an attacker can append/inject a null byte to the end of user input this could cause some outcome that the developer did not expect. 

```PHP
<?php
$file = $_GET['file'];
if (file_exists('/home/wwwrun/'.$file.'.php')) {
    // file_exists will return true as the file /home/wwwrun/../../etc/passwd exists
    include '/home/wwwrun/'.$file.'.png';
    // the file /etc/passwd will be included
}
?>
```

Taking a quick look at this code we can see  that by adding a Null byte to the GET parameter effectively remove the ".png" extension. Without a null byte the file that would be included would be 
```
/home/wwwrun/../../etc/passwd.php 
```
This probably is not a real file. But with the null byte injection we will get the following instead. 
```
/home/wwwrun/../../etc/passwd [%00.php is dropped from the string]
```
www.example.com/vuln.php?temp=../../../etc/passwd%00 


***

**tldr;**
The null byte injection (%00) just tells PHP to ignore the file extension requirement, allowing any file extension to be accessed. 

# How do we exploit this in CrabStick 
Simple 
```
$ python crabstick.py --url="www.example.com/vuln.php?temp=puppy.png" 
```
