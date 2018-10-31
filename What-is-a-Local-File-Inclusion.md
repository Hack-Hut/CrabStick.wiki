Local file inclusion mainly effects web servers that run PHP. Lets look at a common scenario.
Let's say that we have two PHP files (vars.php and test.php). Let's also say that the test.php is embedded in a HTML document that users can visit. _www.example.com/test.php_

_vars.php_
```PHP
<?php
    $color = 'green';
    $fruit = 'apple';
?>
```

_test.php_
```PHP 
<?php
    echo "A $color $fruit"; // A
    include 'vars.php';
    echo "A $color $fruit"; // A green apple
?>
Tech
```

When a users visits _www.example.com/test.php_, the server will interpret and execute anything between the PHP tags. In this case the PHP will echo 

```
A

A green apple
```

The include statement inside _test.php_ will include the variables from var.php. 

**A local file inclusion appears once the parameter to the include statement can be controlled by an attackers input. **


***

Now let's look at something a little more vulnerable. _www.example.com/vuln.php_. This site takes a GET request parameter and passes this to the include statement. This the developer of this piece of code wanted to include pictures in their website, or something trivial. 

vuln.php
```PHP
<?php
if (isset($_GET['temp'])) {
    $file = $_GET['temp'];
    include $file
    // Do something 
} else {
    echo ERROR;
}
```

When accessing the image, the URL will look like this _www.example.com/vuln.php?temp=puppy.png_. What's the problem with this? An attackers input in the get request can directly effect what the PHP code will choose to include. This is poor secure programming and can be easily broken with a specially crafted URL. 

_www.example.com/vuln.php?temp=../../../../../../etc/shadow_

The GET parameter "temp" is passed into the include statement so it will look like the following. 
```PHP
include "../../../../../../etc/shadow" 
```
The "../"'s just tell the server to go back one directory. Once the root directory has been found, the "etc/shadow" is the file that we want to include. There are a couple issues with this. 
* We don't know how many "../"'s we need
    * /etc/shadow
    * ../etc/shadow
    * ../../etc/shadow
    * ../../../../etc/shadow
    * And so on 
* We also don't know if the file exists
* We don't know if the server has permission to even view the file

This URL probably won't work as the server will probably be running as some form of web-deamon that does not have privileges to view the file. So even if there is a local file inclusion vulnerability the attack still won't be able to include the file. So we need to be able to include a file that is on most systems and is a file with global read permissions. On Linux, that is easy. We will use the _/etc/passwd_ file. 
 
_www.example.com/vuln.php?temp=_../../../../../../etc/passwd_ 

This file is used to store Linux account information (this is unshadowed with the /etc/shadow file. So no passwords are stored in this file).

Successful execution of this tells us a few things. 
* The accounts on the system (Important information for other attack vectors) 
* Where the root directory is
* ../../../../../../


***


## How do we exploit this with CrabStick 

Although this example is trivial to execute if you know the location of _etc/passwd_. During a pen-test you won't know how many directories to go back to reach the root directory. CrabStick will do all the trial and error for you. Simply execute the following 

``` bash
$ python crabstick.py --url="www.example.com/vuln.php?temp=puppy.png" 
```
Or
``` bash
$ python crabstick.py -u "www.example.com/vuln.php?temp=puppy.png" 
```
Crabstick will do all the heavy lift and generate a payloads for this URL. 