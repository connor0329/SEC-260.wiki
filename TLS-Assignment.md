# Lab

### **Use Wireshark to capture a HTTPS session - make sure to start the capture before you load the page**

* Start the Wireshark capture
* Open Firefox, type "https://youtube.com"
* Stop the capture

### **Identify the packets that make up the TLS negotiation and certificate exchange**

**TLS Negotiation**

* The TLS handshake starts by sending a "Client Hello" to the server

<img width="1363" alt="image" src="https://github.com/user-attachments/assets/b266323b-948a-4af8-bfef-bff9ed834617" />

* The server then sends a response with "Server Hello" to the client

<img width="1376" alt="image" src="https://github.com/user-attachments/assets/d29a5662-0197-4380-9f47-e8c2fbeac3f0" />

**Certificate Exchange**

* The Server sends its TLS certificate to prove its identity
* It comes after the "Server Hello" packet and says "certificate" in the info tab

<img width="1352" alt="image" src="https://github.com/user-attachments/assets/492b470a-ecb1-4dde-bef7-2d6a23198661" />


### **What details can you find in the server certificate, such as, validity date, certificate authority (issuer), public key**

**Validity Date**

* Specifies the time period during which the certificate is valid and trusted

<img width="1393" alt="image" src="https://github.com/user-attachments/assets/3a2a292d-32d8-49ff-a68b-281a0634b5d9" />

**Certificate Authority (Issuer)**

* The trusted organization that issues and signs the TLS certificate
   * Verifies the identity of the website and ensures secure communication

<img width="1408" alt="image" src="https://github.com/user-attachments/assets/e9c03e3b-a1e0-4265-b351-dcb810eaa054" />

**Public Key**

* Part of the TLS certificate that is used for encryption
   * Helps secure data by allowing the client to encrypt information that only the server can decrypt using its private key

<img width="1424" alt="image" src="https://github.com/user-attachments/assets/d94972d7-73ee-4deb-9380-69d5aa7a29f9" />


### **Important Information**

**What is TLS and what is it used for**

* TLS is a security protocol that encrypts data to protect online communication
* It is used to secure websites (HTTPS), emails, messaging, and other internet services 