# Lab

### **Copy the Web Server Certificate (websrv.crt) and Web Server Private Key (websrv.key) into new directories (/etc/pki/tls/certs and etc/pki/tls/private)**

* Copy your web server certificate (websrv.crt) to /etc/pki/tls/certs
   * cp /root/websrv.crt /etc/pki/tls/certs
* Copy your web server private key (websrv.key) to /etc/pki/tls/private
   * cp /root/websrv.key /etc/pki/tls/private

### **Install mod_ssl**

* Intsall mod_ssl to enable HTTPS support on your Apache web server
   * dnf install -y mod_ssl

### **Edit the Apache SSL configuration file (etc/httpd/conf.d/ssl.conf) used to configure HTTPS on a web server running Apache**

* Edit the config file to make sure it has the correct path and file name for both the certificate file and key file   
   * vi etc/httpd/conf.d/ssl.conf

<img width="343" alt="image" src="https://github.com/user-attachments/assets/96b81873-3350-4590-b61a-7e321d6bbe78" />

### **Restart Apache**

* systemctl restart httpd
* systemctl enable httpd

### **Update firewall to allow HTTPS traffic**

* firewall-cmd --add-service=https --permanent
* firewall-cmd --reload


# Deliverables

### **Submit screenshot of a browser loading your server using your HTTPS**

<img width="729" alt="image" src="https://github.com/user-attachments/assets/3062bc7c-55f8-46e9-93b7-44541b4a5338" />

# Important Facts

### **What directory am I copying my web server certificate to and why**

* /etc/pki/tls/cerrs is the default directory where SSL/TLS certificates are stored on Rocky Linux

### **What directory am I copying my web server private key to and why**

* /etc/pki/tls/private is a restricted directory with limited access to ensure only privileged user (like root) can access the key
   * The private key is sensitive because it is used to decrypt HTTPS traffic

### **What is mod_ssl**

* mod_ssl is an Apache module that enables SSL/TLS encryption for your web server, which allows it to serve HTTPS traffic
   * It enables Apache (httpd) to use SSL/TLS
   * It allows your certificate and private key to be used for securing connection
   * It ensures encryption between the client (browser) and your server

### **How HTTPS works with a Certificate and Private key**

1. Browser Requests HTTPS Connection

* A user enters https://yourserver.com, and the browser requests an SSL/TLS connection.

2. Server Sends the SSL Certificate

* The web server responds with its SSL certificate.

3. Browser Verifies the Certificate

* If the certificate is valid (issued by a trusted CA), the browser accepts it.
* If it’s self-signed, the browser will show a security warning.

Secure Handshake with Private Key

* The browser and server perform an SSL/TLS handshake, using the private key to establish a secure encrypted connection.