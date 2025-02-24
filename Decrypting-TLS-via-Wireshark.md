# Lab

### **Create the Log file**

* Log onto your windows VM
* Right click the windows icon, select run, type "SystemPropertiesAdvanced"
* Select "Environment Variables"
* Select "new" under "system variables" to create a new system variable
* Fill out like this:
   * Variable Name: SSLKEYLOGFILE
   * Variable Value: c:\users\champlain\sslkey.log.log

### **Test Logging**

* Open chrome and got to a HTTPS website
* Open your "SSLKEYLOG" file that stored in "c:\users\champlain"
* You should see some key info recored:

<img width="524" alt="image" src="https://github.com/user-attachments/assets/99139013-9e38-4c2a-a010-16a316948a38" />




### **Install Wireshark**

* On your browser Install Wireshark 64-bit for Windows

### **Configure Wireshark**

* Open up Wireshark > Edit > Preferences
* Click on Protocols and browse to TLS
* Under "Pre Master Secret Log File" select the "SSLKEYLOG" file we just created
   * Apply, Ok
* Restart Wireshark
* Start a capture
* Open chrome, browse to "https://192.168.4.243" until the page displays
   * Stop the capture
* In wireshark, filter for the ip address above "192.168.4.243"
   * ip.addr == 192.168.4.243
* You should see the GET requests and responses decrypted


# Deliverables

** Post a screenshot of the keys in your SSL KeyLog file, and post a screenshot of decrypted SSL packet in Wireshark with the super secret phrase

<img width="717" alt="image" src="https://github.com/user-attachments/assets/fba0a1b8-a953-4b05-99eb-31c815596ee7" />

Logs from the SSLKEYLOG file we made that records the session keys for TLS connections

<img width="727" alt="image" src="https://github.com/user-attachments/assets/cdabc3d7-672b-4311-974e-af0143a64fba" />

A decrypted HTTPS packet captured when I accessed the website 192.168.4.243 containing the super secret phrase

# Important Facts

### **What is the log file**

* The log file (SSLKEYLOG) stores TLS session keys that allow Wireshark to decrypt HTTPS traffic

### **What is a SSL Key log**

* A file that stores session keys using TLS/SSL connections
  * These keys allow Wireshark to decrypt encrypted HTTPS traffic for analysis

**How it works**

* The SSLKEYLOG environment variable instructs browsers (like Chrome) to export session keys to the specified log file (c:/users/champuser/sslkeylog.log)
   * These keys include "Client Random Values" and "Master Secrets" which are essential for decrypting TLS traffic
   * Wireshark uses this file to match encrypted network traffic with the correct decryption keys, making HTTPS traffic readable

### **What is SSL**

* SSL (Secure Sockets Layer) is a protocol designed to provide secure communication over a computer network, specifically for websites using HTTPS
   * It encrypts traffic transferred between a client (a web browser) and a server to protect sensitive information like passwords, credit card details, and messages
