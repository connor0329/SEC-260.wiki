# Lab

### **Beginning Steps**

* In vCenter, select the Rocky VM and then edit its settings (it's a right-click)
* Validate its network adapter is set to to WAN, and OK out
* Power on VM, then login using default credentials 
   * root
   * Ch@mp@1n!22


**To tidy up the OS a bit after logging in:** 

* Change your root’s default password & do not forget it, "passwd"
   *  "Lacrossekid3"

* Change your system hostname permanently, "nmtui"
   * Set system hostname, "Connor"


### **1. Setting up HTTP**

**Downloading HTTP**

* First download Apache/HTTP 
   *  dnf install -y httpd 

**Enabling HTTP Daemon to start on boot, starting the Apache service, and checking its status**

* Type the following
   * systemctl enable httpd && systemctl start httpd && systemctl status httpd | grep -i “active”

**Allowing HTTP through the firewall**

* Type the following
   * firewall-cmd --permanent --add-port=80/tcp
* Reload the firewall
   * firewall-cmd --reload
* Verify that firewall is open
   * firewall-cmd --query-port=80/tcp

### **2. Testing the Server**

* Type the following 
   *  curl -s http://10.0.17.15 | grep -i "powered by rocky linux" 
* Preparing Rocky to use applications like a web browser by installing some needed packages
   * dnf install -y dnf-plugins-core
   * dnf install -y epel-release
   * dnf config-manager --set-enabled powertools
   * dnf update -y
   * dnf install -y lynx


