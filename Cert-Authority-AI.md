# Lab

### **Certificate Authority**

* Launch CA 
   * User: root, Password: Ch@mpl@1n!22
* Create a directory structure for the CA (Certificate Authority)
   * mkdir -p /root/ca/{certs,crl,newcerts,private}
* 


# Important Facts

### **What is a Certificate Authority and how it is being used in this lab**

* A Certificate Authority is a trusted entity that issues digital certificates, which validate the identity of websites, organizations or individuals 
   * In this lab CA is being used to create and manage digital certificates for secure communications between web servers
* This lab setup involves two hosts :

1. Web Server (Host 1), "rocky": Running Apache httpd with a default HTTP URL 

2. Certificate Authority (Host 2), "CA": A fresh install that will act as the CA

* The CA's role in this lab:

1. Generating its own private key and self-signed certificate

2. Verifying the identity of the web server (Host 1)

3. Issuing a signed digital certificate for the web server

### **What are the directories for and how are they used**

* The -p flag in the directory construction command, ensure the /root/ca directory is created and then creates the subdirectories, "{certs,crl,newcerts,private}" within it 