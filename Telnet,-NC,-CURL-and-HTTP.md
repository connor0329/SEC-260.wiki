# Lab

### **Install Telnet**

* Type "sudo dnf install telnet"

### **Connecting to webserver via telnet as well as inputting the HTTP Message request**

* After telnet is installed type "telnet 10.0.15.17 8008"
* Once says "connected to 10.0.15.17", type:
GET / HTTP/1.1
Host 10.0.15.17
* Make sure to hit enter twice after typing the above

### **Use the netcat command to query the web server about the Methods they support**

**Download netcat**

* Type "sudo dnf install nc -y"

**Using netcat to query the web server for what methods it supports**

* Type "echo -e "OPTIONS / HTTP/1.1\r\nHost: 10.0.17.15\r\nConnection: close\r\n\r\n" | nc 10.0.17.15 8008"

### **Using the curl command to connect to the web server and retrieve the web page**

**Install curl**

* Type "sudo dnf install curl -y"

**Connecting to the web server and retrieving the web page**

* Type "curl http://10.0.17.15:8008/"
