# **Lab 4 Report**  
##### CSCY 4742: Cybersecurity Programming and Analytics, Spring 2026

**Name & Student ID**: Adam Vanbaelinghem, 110367801

---

# **Part 1: Reconnaissance & Scanning**  

### **Task 1: Host Discovery**  
#### **Screenshot:**  
![netdiscover output](Screenshots/P1_netdiscover.png)  

#### **Answers to Questions:**  
1️⃣ What does `netdiscover` do, and what protocol does it use?  
netdiscover is a network reconnaissance tool used to identify active hosts on a local network. It works by sending ARP requests and listening for ARP replies from devices on the subnet. Because ARP operates at Layer 2 of the OSI model, it can discover hosts even when ICMP ping responses are disabled.

2️⃣ What is the IP address of Metasploitable 2 (M2) in your network?  
The IP address of the Metasploitable 2 machine discovered on the network is **192.168.64.10**.

---

### **Task 2: Service Discovery (Nmap Scan)**  
#### **Screenshot:**  
![nmap -sS scan results](Screenshots/P1_nmap_sS_scan.png)  

#### **Answers to Questions:**  
3️⃣ Based on your scan results, list all open ports on M2.  
The Nmap scan identified multiple open ports including FTP (21), SSH (22), Telnet (23), SMTP (25), HTTP (80), MySQL (3306), PostgreSQL (5432), and Apache Tomcat (8180).

4️⃣ What is the most dangerous open service on the target? Justify your answer.  
One of the most dangerous services discovered is Telnet (port 23). Telnet allows remote command-line access but transmits authentication credentials in plaintext. This makes it easy for attackers to intercept usernames and passwords. Additionally, the system allows login using default credentials (msfadmin / msfadmin), which significantly increases the risk of unauthorized access.

---

### **Task 3: Detailed Service Version Discovery**  
#### **Screenshot:**  
![nmap -sV scan results](Screenshots/P1_nmap_version_scan.png)  

#### **Answers to Questions:**  
5️⃣ What version of FTP is running on M2?  
The FTP service running on the target system is **vsFTPd 2.3.4**.

6️⃣ Why is version detection important in penetration testing?  
Version detection identifies the exact software and version running on open ports. This information allows security analysts to search vulnerability databases and determine whether known exploits exist for those specific services.

---

### **Task 4: Understanding Common Services**  
#### **Answers to Questions:**  
7️⃣ Explain the difference between FTP, SSH, and Telnet in your own words.  
FTP is used to transfer files between systems but typically does not encrypt credentials or data. SSH provides secure encrypted remote login and command execution. Telnet also provides remote command-line access but does not encrypt communications, making it insecure.

8️⃣ Why is Telnet considered insecure compared to SSH?  
Telnet is insecure because it sends usernames, passwords, and session data in plaintext. Anyone monitoring network traffic can capture these credentials. SSH encrypts the entire session, protecting authentication and command data.

---

### **Task 5: Checking for Default or Weak Credentials**  
#### **Screenshots:**  
![FTP and Telnet login attempts](Screenshots/P1_credentials_test.png)  

#### **Answers to Questions:**  
9️⃣ Were you able to log in anonymously to FTP? What files are visible?  
Yes. Anonymous login to the FTP service was successful using the username "anonymous" with a blank password. When listing the directory contents using the ls command, no files were displayed in the root directory.

🔟 Were you able to log into Telnet? Why is this a security risk?  
Yes. Login via Telnet was successful using the default credentials msfadmin / msfadmin. This is a security risk because default credentials are widely known and can easily be exploited by attackers. Additionally, Telnet does not encrypt authentication data.

---

### **Task 6: Search for Exploits (Pre-Exploitation)**  
#### **Screenshots:**  
![searchsploit results](Screenshots/P1_exploit_search1.png)
![Metasploit search results](Screenshots/P1_exploit_search2.png)  

#### **Answers to Questions:**  
1️⃣1️⃣ How many exploits are available for vsftpd 2.3.4?  
Two exploits were identified for vsftpd 2.3.4 using searchsploit: a Python exploit script and a Metasploit module.

1️⃣2️⃣ How can a system administrator protect against such exploits?  
Administrators can mitigate these risks by updating vulnerable software, disabling unnecessary services, replacing insecure protocols like Telnet with SSH, enforcing strong authentication policies, disabling anonymous FTP access, and implementing monitoring or intrusion detection systems.

---

# **Part 2: Exploiting VSFTPD 2.3.4**  

### **Task 1: Identify the VSFTPD 2.3.4 Service**  
#### **Screenshot:**  
![nmap -sV -p 21 results](Screenshots/P2_vsftpd_version_scan.png)  

#### **Answers to Questions:**  
1️⃣ What version of VSFTPD is running on M2?  
The FTP service running on the Metasploitable 2 system is **vsFTPd 2.3.4**.

2️⃣ Why is VSFTPD 2.3.4 vulnerable?  
VSFTPD 2.3.4 is vulnerable because a malicious backdoor was inserted into the source code of this version. When a specially crafted username containing the characters ":)" is used during login, the server triggers a hidden backdoor that opens a shell on port 6200, allowing an attacker to execute commands remotely.

---

### **Task 2: Exploit VSFTPD 2.3.4 Using Metasploit**  
#### **Screenshots:**  
![Metasploit exploit execution](Screenshots/P2_metasploit_vsftpd_exploit.png)  

#### **Answers to Questions:**  
3️⃣ What happens when the exploit runs successfully?  
When the exploit runs successfully, the attacker triggers the hidden backdoor in VSFTPD 2.3.4. This causes the server to open a shell on port 6200, allowing the attacker to execute commands remotely on the Metasploitable 2 system.

4️⃣ What privileges do you have after exploitation?  
After successful exploitation, the attacker gains **root privileges** on the target system. This provides full administrative control over the machine.

---

### **Task 3: Analyze the Backdoor in Metasploit Code**  
#### **Screenshots:**  
![Exploit code section](Screenshots/P2_exploit_code.png)  

#### **Answers to Questions:**  
5️⃣ What does `nsock = self.connect(false, {'RPORT' => 6200}) rescue nil` do?  
This line attempts to establish a connection to port **6200** on the target system. Port 6200 is where the VSFTPD backdoor opens a shell after the exploit is triggered. The `rescue nil` portion prevents the program from crashing if the connection fails.

6️⃣ How does the `:)` username trigger the exploit?  
The compromised version of VSFTPD 2.3.4 was intentionally modified so that if a username containing the characters ":)" is used during login, the server activates a hidden backdoor. This backdoor spawns a command shell on port 6200, which attackers can connect to in order to run commands on the system.

---

### **Task 4: Gaining a Shell Without Metasploit (Manual Exploitation)**  
#### **Screenshots:**  
![Manual exploitation using nc](Screenshots/P2_manual_vsftpd_shell.png)  

#### **Answers to Questions:**  
7️⃣ Why does the backdoor shell grant root access?  
The backdoor shell grants root access because the VSFTPD service on Metasploitable 2 runs with root privileges. When the backdoor creates the shell, it inherits the same privileges as the service that launched it.

8️⃣ How would you detect and prevent this attack on a real system?  
This attack could be detected by monitoring unusual FTP login attempts or connections to unexpected ports such as 6200. Intrusion detection systems and log monitoring could also detect suspicious authentication attempts. To prevent the attack, administrators should update the FTP server to a secure version, verify the integrity of installed software, disable unnecessary services, restrict network access using firewalls, and replace insecure services where possible.

---

# **Part 3: Exploiting Apache Tomcat Manager**  

### **Task 1: Identify the Apache Tomcat Service**  
#### **Screenshot:**  
![nmap -sV -p 8180 results](Screenshots/P3_tomcat_nmap.png)  

#### **Answers to Questions:**  
1️⃣ What version of Apache Tomcat is running on M2?  
The service running on port 8180 is the Apache Tomcat web server, identified by Nmap as the Apache Tomcat/Coyote JSP engine. This service hosts the Tomcat Manager interface used for deploying web applications.

---

### **Task 2: Check for Weak Credentials**  
#### **Screenshots:**  
![Tomcat login attempt](Screenshots/P3_tomcat_login.png)  

#### **Answers to Questions:**  
2️⃣ Were you able to log in using the default credentials?  
Yes. The default credentials provided in the lab instructions allowed access to the Tomcat Manager interface. This demonstrates how weak or default credentials can allow attackers to gain administrative access to application management interfaces.

---

### **Task 3: Exploit Default Tomcat Credentials Using Metasploit**  
#### **Screenshots:**  
![Metasploit exploitation of Tomcat Manager Deploy](Screenshots/P3_tomcat_msf_exploit.png)  

#### **Answers to Questions:**  
3️⃣ What does the Tomcat Manager Deploy exploit do?  
The Tomcat Manager Deploy exploit uses valid Tomcat Manager credentials to upload a malicious WAR file to the server. When deployed, this WAR file executes a payload that opens a reverse shell connection back to the attacker, allowing remote command execution on the target machine.

4️⃣ What kind of access do you get after a successful exploit?  
After successful exploitation, the attacker receives a Meterpreter reverse shell connected to the target system. This allows the attacker to execute commands remotely on the machine under the privileges of the Tomcat service account.

---


### **Task 4: Gaining a Reverse Shell**  
#### **Screenshots:**  
![Gaining a Reverse Shell](Screenshots/P3_tomcat_shell.png)  

#### **Answers to Questions:**  

5️⃣ What risks are associated with **default credentials**?  
Default credentials pose a major security risk because they are publicly known and easily exploited by attackers. If administrators fail to change them, attackers can gain unauthorized access to administrative interfaces such as the Tomcat Manager and deploy malicious applications or execute remote commands.

6️⃣ How would you prevent this attack in a real-world environment?  
This attack can be prevented by removing or changing default credentials, restricting access to the Tomcat Manager interface, applying proper authentication and authorization controls, keeping the server updated with security patches, and limiting administrative interfaces to trusted networks or VPN access.

---

# **Part 4: Exploiting PostgreSQL Authentication**  

### **Task 1: Identify the PostgreSQL Service**  
#### **Screenshot:**  
*(Insert Screenshot of `nmap -sV -p 5432` scan results)*  

#### **Answers to Questions:**  
1️⃣ What version of PostgreSQL is running on M2?  
*(Provide your answer here)*  

2️⃣ Why is it important to **check the version** of a database service before attacking?  
*(Provide your answer here)*  


---

### **Task 2: Check for Weak PostgreSQL Authentication**  
#### **Screenshots:**  
*(Insert Screenshot of PostgreSQL login attempt and database queries)*  

#### **Answers to Questions:**  
3️⃣ Were you able to connect with default credentials?  
*(Provide your answer here)*  

4️⃣ What privileges does the `postgres` user have?  
*(Provide your answer here)*  

---

### **Task 3: Exploit PostgreSQL for Remote Code Execution**  
#### **Screenshots:**  
*(Insert Screenshot of successful Metasploit exploitation of PostgreSQL)*  

#### **Answers to Questions:**  
4️⃣ What happens when this exploit runs successfully?  
*(Provide your answer here)*  

---

# **Part 5: Writing and Testing the VSFTPD 2.3.4 Exploit**  

### **Task 1: Writing a Ruby Exploit for VSFTPD 2.3.4**  
#### **Code Submission:**  
*(Attach `vsftpd_exploit.rb` as a separate file or paste the code here)*  

#### **Screenshot:**  
*(Insert Screenshot of the Ruby exploit execution)*  

#### **Answers to Questions:**  

1️⃣ **What does `TCPSocket.new(target_ip, ftp_port)` do?**  
*(Provide your answer here)*

2️⃣ **Why does the exploit send `USER hacker:)`?**  
*(Provide your answer here)*

3️⃣ **What is the purpose of connecting to port 6200 after sending the malicious username?**
*(Provide your answer here)*  

4️⃣ **What error handling mechanisms are present in this script?**
*(Provide your answer here)*  

5️⃣ **How can system administrators prevent such backdoor exploits?**  
*(Provide your answer here)*



---

### **Task 2: Rewriting the Exploit in Python**  
#### **Code Submission:**  
*(Attach `vsftpd_exploit.py` as a separate file or paste the code here)*  

#### **Screenshot:**  
*(Insert Screenshot of the Python exploit execution)*  

#### **Answers to Questions:**  

1️⃣ **What are the main differences between the Ruby and Python exploits?**  
*(Provide your answer here)*

2️⃣ **Which language was easier to use for writing this exploit? Why?**  
*(Provide your answer here)*

3️⃣ **What are the advantages of using Metasploit vs. writing exploits manually?**  
*(Provide your answer here)*


4️⃣ **What real-world security lessons did you learn from this vulnerability?**  
*(Provide your answer here)*   