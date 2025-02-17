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

1. 

2.

### **What are the directories for and how are they used**

* The -p flag in the directory construction command, ensure the /root/ca directory is created and then creates the subdirectories, "{certs,crl,newcerts,private}" within it 