### Make Google Chrome Show HTTP and WWW Again in Address Bar

```
chrome://flags/#omnibox-ui-hide-steady-state-url-scheme-and-subdomains
```

Set the option named **Omnibox UI Hide Steady-State URL Scheme** and Trivial Subdomains. Set it to Disabled.


### How to Check Open TCP/IP Ports in Windows
Url:	https://www.howtogeek.com/howto/28609/how-can-i-tell-what-is-listening-on-a-tcpip-port-in-windows/

```
$ netstat -aon

TCP    127.0.0.1:53           0.0.0.0:0              LISTENING       14452
TCP    127.0.0.1:843          0.0.0.0:0              LISTENING       14324
TCP    127.0.0.1:1527         0.0.0.0:0              LISTENING       18088
```
```
$ taskkill /F /PID 18088
```

### mklink

```
Creates a symbolic link.

MKLINK [[/D] | [/H] | [/J]] Link Target

        /D      Creates a directory symbolic link.  Default is a file
                symbolic link.
        /H      Creates a hard link instead of a symbolic link.
        /J      Creates a Directory Junction.
        Link    Specifies the new symbolic link name.
        Target  Specifies the path (relative or absolute) that the new link
                refers to.
```

* Title:	windows - View a list of symbolic links on system? - Super User
  * Url:	https://superuser.com/questions/496092/view-a-list-of-symbolic-links-on-system

````
$ dir /AL /S C:\
````

Create a file symbolic link so that typing pad.exe will allow you to launch notepad.exe.

```
$ mklink pad.exe notepad.exe
```

The /H option will create a hard link rather than a symbolic link. 
The difference between a hard link and a standard symbolic link is that instead of 
working like a shortcut, a hard link is more like renaming the file. 
make the operating system treat pad.exe as if it were actually notepad.exe.

```
$ mklink /H pad.exe notepad.exe
```

Using the /D option will create a symbolic link to a folder.
Create a symbolic link called fruit that points directly to the folder oranges.

```
$ mklink /D c:\fruit c:\apples\bananas\oranges
$ RMDIR c:\fruit #(this will not delete directory contents)
```

The /J option will create a hard link to a folder. 
This is also called a directory junction (a.k.a. junction point) and instead of working like a 
shortcut to a folder, a hard link works more like a regular folder. 
Will make the operating system work with the long directory 
structure c:\apples\bananas\oranges just as if it were a single directory named c:\fruit.


```
$ mklink /J c:\fruit c:\apples\bananas\oranges
$ RMDIR c:\fruit #(this will not delete directory contents)
```

***

### Kill a process using Taskkill
```
$ taskkill /F /PID 1392
```
***
### System Requirements
![](https://i.imgur.com/ZOmHMe8.png)

### Hosts file location
[file:///C:/Windows/System32/drivers/etc/hosts](file:///C:/Windows/System32/drivers/etc/hosts)
***

### net help
```
The syntax of this command is:

NET HELP
command
     -or-
NET command /HELP

  Commands available are:

  NET ACCOUNTS             NET HELPMSG              NET STATISTICS
  NET COMPUTER             NET LOCALGROUP           NET STOP
  NET CONFIG               NET PAUSE                NET TIME
  NET CONTINUE             NET SESSION              NET USE
  NET FILE                 NET SHARE                NET USER
  NET GROUP                NET START                NET VIEW
  NET HELP

  NET HELP NAMES explains different types of names in NET HELP syntax lines.
  NET HELP SERVICES lists some of the services you can start.
  NET HELP SYNTAX explains how to read NET HELP syntax lines.
  NET HELP command | MORE displays Help one screen at a time.
```
