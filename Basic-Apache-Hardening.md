# Lab

### **Find version of Apache for web server via Chrome Developer Mode**

* Find the IP address of your web server
   * ip a (on your web server)
* Launch a Kali box 
   * Launch Chrome
   * Click f12 to open developer mode
* In developer mode click the network tab
   * Click on the "10.0.17.15" response header
   * Look for "Server" followed by the Apache Version of your web box
   * My Apache Version is 2.4.37

### **Remove the Apache version via web developer on Chrome, on Web server**

* Launch web server
* Edit the Apache Config file to restrict the header to only display "Apache", not the version number, and remove the footer from error pages
   * vi /etc/httpd/conf/httpd.conf
   * Add "ServerTokens Prod" and "ServerSignature Off" at the end of the file
* Restart Apache
   * systemctl restart httpd

### **Create a Test directory with "hello" and "hi" files inside**

* Change to the Apache root directory
   * cd /var/www/html
* Create a "test" folder 
   * mkdir test
* Create the "hello" and "hi" files
   * echo "this is my hi file" > hi
   * echo "this is my hello file" > hello
* Open a browser on the Kali box and to test this newly made directory
   * https://10.0.17.15/test
* As you can see it exposes the files/folder you may not want to be shown

### **Restrict Directory Browsing**

* Edit the Apache config file to disable all optional features for the the /var/www/html directory, including paths and other files listed within
   * vi /etc/httpd/conf/httpd.conf
   * Look for the web root directory (/var/www/html), edit like this:

<img width="411" alt="image" src="https://github.com/user-attachments/assets/aaea7655-9988-4504-9689-8fa0d3bc7361" />

* Restart Apache
   * systemctl restart httpd

### **Disable TRACE method for telnet**

* Edit the Apache config file to disable Trace
   * vi /etc/httpd/conf/httpd.conf
   * Add at the bottom "TraceEnbale off"
* Restart Apache
   * systemctl restart httpd


# Deliverables

### **Use Google Chrome Developer (F12) - Network - and look at Response Headers, Apache version should be gone, Take Screenshot**

<img width="732" alt="image" src="https://github.com/user-attachments/assets/6b4acfa5-2dce-408c-bebf-8261257da1aa" />

### **Take screenshot of Directory Listing**

<img width="464" alt="image" src="https://github.com/user-attachments/assets/94c98e7e-f0b4-41f5-a9f7-5666793121d1" />

### **Take Screenshot of your Forbidden Message**

<img width="411" alt="image" src="https://github.com/user-attachments/assets/5daa2d03-f0e7-49e4-9370-71cb3826c67b" />

### **Submit screenshot of a TRACE with script tags in it**

<img width="285" alt="image" src="https://github.com/user-attachments/assets/30dc00b7-cdcb-4f29-99ba-b36e41d31f7a" />

### **Submit screenshot of 405 Response**

<img width="304" alt="image" src="https://github.com/user-attachments/assets/9eee6de7-7dad-4ee1-97c4-266bc81e768b" />

# Important Information

### **What is Directory Browsing**