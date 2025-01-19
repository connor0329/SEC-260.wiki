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

**Enabling HTTP Daemon**

* First download Apache/HTTP 
   *  dnf install -y httpd 
* Type the following
* systemctl enable httpd && systemctl start httpd && systemctl status httpd | grep -i “active”
