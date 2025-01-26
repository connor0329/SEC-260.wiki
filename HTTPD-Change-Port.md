# Lab

Changing the port number Apache (HTTPD) listens on via the config file

### **Changing the port number for Apache (HTTPD) in the config file**

* Type "sudo vi /etc/httpd/conf/httpd.conf"
* In the config file look for the line "Listen 80"
* Change it to "Listen 8008"

### **Restart Apache**

* Type "sudo systemctl restart httpd"
* To check the status type, "sudo systemctl status httpd"

### **Update firewall to allow port "8008"**

* Add a rule to allow traffic on port "8008", "sudo firewall-cmd --permanent --add-port=8008/tcp"
* Reload the firewall to apply the changes, "sudo firewall-cmd --reload"
* Confirm the firewall was added, "sudo firewall-cmd --list-ports"

