# Lab

### **Install Telnet**

* Type "sudo dnf install telnet"

### **Connecting to webserver via telnet as well as inputting the HTTP Message request**

* After telnet is installed type "telnet 10.0.15.17 8008"
* Once says "connected to 10.0.15.17", type:
Get / HTTP/1.1
Host 10.0.15.17
* Make sure to hit enter twice after typing the above

### **Use the netcat command to query the web server about the Methods they support**

**Download netcat**

* Type "sudo dnf install netcat"

**Using netcat to query the web server for what methods it supports**

* Type nc -zv 10.0.17.15 8008, should say connection succeeded 
* To query the web serve type, "OPTIONS / HTTP/1.1\r\nHost: <server_domain>\r\n\r\n"


