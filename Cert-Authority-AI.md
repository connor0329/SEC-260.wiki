# Lab

### **Certificate Authority (CA) Step 1**

* Launch CA 
   * User: root, Password: Ch@mpl@1n!22
* Create a directory structure for the CA (Certificate Authority)
   * mkdir -p /root/ca/{certs,crl,newcerts,private}
* Create necessary files which are used to track issued certificates
  * touch /root/ca/index.txt
  * echo 1000 > /root/ca/serial
* Generate the CA's private key
  * openssl genrsa -out /root/ca/private/ca.key 4096
* Generate a self signed certificate valid for 10 years with "Joyce310" as the specified organization, unit, and common
   * openssl req -new -x509 -key /root/ca/private/ca.key -out /root/ca/certs/ca.crt -days 3650 -subj "/O=Joyce310/OU=Joyce310/CN=Joyce310"

### **Web Server (rocky) Step 2**

* Generate a private key for the web server
   * openssl genrsa -out /root/websrv.key 2048
* Generate a Certificate Signing Request (CSR) with the same organization, unit, and common name as the CA
   * openssl req -new -key /root/websrv.key -out /root/websrv.csr -subj "/O=Joyce310/OU=Joyce310/CN=Joyce310"
* Transfer the CSR to the CA
   * Find out the IP address of your CA server, "ip a"
   * scp /root/websrv.csr root@:10.0.17.51/root/ca
   * It will ask for the CA server's password, "Ch@mpl@1n!22"

### **Certificate Authority (CA) Step 3**

* Edit the OpenSSL config file to change the file paths as well as disable so unnecessary features:
   * vi /etc/pki/tls/openssl.cnf
   * Edit like this:

<img width="300" alt="image" src="https://github.com/user-attachments/assets/1fd50af3-ee02-4cd8-b297-451ebe9fb916" />

<img width="256" alt="image" src="https://github.com/user-attachments/assets/06002fc0-0ff4-498e-8314-ec1bc96e8cee" />

* Sign the CSR and create a certificate valid for 1 year
   * openssl ca -in /root/ca/websrv.csr -out /root/ca/websrv.crt -days 365
* Transfer the signed certificate back to the Web Server 
   * scp /root/ca/websrv.crt root@10.0.17.15:/root/

# Deliverables
Submit as screenshots with descriptions cat outputs from your VMs of:

### **ca.crt**

<img width="484" alt="image" src="https://github.com/user-attachments/assets/c8aebf00-a83f-4832-a2c8-9174a95614e5" />

* This is the CA's public certificate used to sign and verify server certificates

### **websrv.key**

<img width="320" alt="image" src="https://github.com/user-attachments/assets/7d0260e6-402f-4457-af73-f66d28c016e0" />

* This is the private key for the web server, which is needed for encrypted communication

### **websrv.crt**

<img width="330" alt="image" src="https://github.com/user-attachments/assets/72f8914f-e9a4-4a45-b982-26d76dbce230" />

* This certificate was issued by the CA to authenticate the web server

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

### **What are the directories in CA for and how are they used**

* /root/ca: Main directory for all CA related files
* Private: Stores the CA's private key
* Certs: Contains issued certificates
* Newcerts: Stores newly generated certificates
* crl: Used to store Certificate Revocation Lists
* The -p flag in the directory construction command, ensure the /root/ca directory is created and then creates the subdirectories, "{certs,crl,newcerts,private}" within it 

### **What are the necessary files for**

* index.txt: to track issued certificates
* serial: maintains certificate serial numbers
   * "echo 1000" writes the value 1000 to the serial file
   * The serial number starts at 1000 and increments with each new certificate issued by the CA
* ca.key: Private key for CA
* ca.crt: CA certificate
* websrv.key: Private key for the server
* websrv.csr: Certificate Signing Request (CSR) for the server

### **Why does the CA need a private key**

* Signing Certificates: The CA uses its private key to sign certificates it issues, which validates their authenticity 
* Creating Trust: The CA's signature, generated with its private key, establishes trust in the certificate it issues
* Enabling Encryption: The CA's private key indirectly enables secure communication by validating the public keys used in the encryption 

### **What is the self-signed CA certificate**

* A self signed certificate is a root certificate that is signed by its own private key rather than being trusted by a third-party Certificate Authority
* Self signed CA's are normally used for:
   * Setting up a private Certificate Authority for internal use within an 
     organization
   * Testing environments where external validation is not required
   * Situations where the issuer and the sole user are the same entity

### **What is openssl**

* OpenSSL is an open-source software library and command-line tool that provides functions for secure communication over computer networks
* Key features of OpenSSL are:
   * Encryption and Decryption of data
   * Digital signatures and certificate management
   * Generation of Public and Private Keys
   * Creation and Verification of SSL/TLS certificates
* OpenSSL is used for:
   * Enabling HTTPS for secure browsing 
   * Securing email communications
   * Managing SSL/TLS certificates for servers
   * Implementing secure connections in applications 
* The OpenSSL toolkit has three main components 
   * libcrypto: A library providing general purpose cryptographic functions 
   * libssl: A library implementing the SSL and TLS protocols
   * A command line utility for performing cryptographic tasks 

### **Why does the web server need a private key**

* The web server needs a private key for several purposes in SSL/TLS communication
   * Authentication: The private keys proves the web server's identity during the SSL/TLS handshake, it shows that the server owns the corresponding public key in its SSL/TLS certificate
   * Key Exchange: During the handshake, the private key is used to securely establish a shared symmetric key for encrypting the session data
   * Digital Signatures: The private key signs the data during the SSL/TLS connection, ensuring data integrity
   * Decryption: In some cases, the private key can be used to decrypt data that was encrypted using the server's public key

### **What is a Certificate Signing Request (CSR) and how is it being used in the lab**

* A Certificate Signing Request (CSR) is an encoded message sent from an application to a CA to apply for a digital certificate
* How CSR is used in the lab
   * Generation: The CSR is created on the web server (Host 1) using the OpenSSL command
   * Transfer: The CSR is then transferred from the web server to the CA (Host 2) 
   * Signing: On the CA server, the CSR is used to generate and sign a digital certificate for the web server

 

# Specific Commands 
[CA Commands Step 1](#certificate-authority-ca-step-1)

**openssl genrsa -out /root/ca/private/ca.key 4096**
* 
**openssl req -new -x509 -key /root/ca/private/ca.key -out /root/ca/certs/ca.crt -days 3650 -subj "/O=Joyce310/OU=Joyce310/CN=Joyce310"**

[Web Server Command Step 2](#web-server-rocky-step-2)

**openssl genrsa -out /root/websrv.key 2048**
**openssl req -new -key /root/websrv.key -out /root/websrv.csr -subj "/O=Joyce310/OU=Joyce310/CN=Joyce310"**
**scp /root/websrv.csr root@:10.0.17.51/root/ca**

[CA Commands Step 3](#certificate-authority-ca-step-3)

**openssl ca -in /root/ca/websrv.csr -out /root/ca/websrv.crt -days 365**
**scp /root/ca/websrv.crt root@WEB_SERVER_IP:/root/**