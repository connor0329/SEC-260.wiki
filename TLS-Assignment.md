# Lab

### **Use Wireshark to capture a HTTPS session - make sure to start the capture before you load the page**

* Start the Wireshark capture
* Open Firefox, type "https://youtube.com"
* Stop the capture

### **Identify the packets that make up the TLS negotiation and certificate exchange**

**TLS Negotiation**

* The TLS handshake starts by sending a "Client Hello" to the server

<img width="1213" alt="image" src="https://github.com/user-attachments/assets/508e4920-d5a0-4210-ab6c-6bfe2e046317" />

* The server then sends a response with "Server Hello" to the client

<img width="1412" alt="image" src="https://github.com/user-attachments/assets/420051b1-930f-40fc-9ac5-a8c6c9fa4bfd" />


**Certificate Exchange**

* The Server sends its TLS certificate to prove its identity
* It comes after the "Server Hello" packet and says "certificate" in the info tab

<img width="1352" alt="image" src="https://github.com/user-attachments/assets/492b470a-ecb1-4dde-bef7-2d6a23198661" />


