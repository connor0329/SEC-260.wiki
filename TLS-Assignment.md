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


### ****


