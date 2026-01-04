# **Deploying a TPot Honeypot to Capture Real-World Attack Telemetry**

While scrolling on LinkedIn, I came across someone’s post about deploying a Tpot honeypot and the attacker telemetry they managed to collect, and it caught my attention straight away as the data looked genuinely useful and the project seemed interesting. So, I decided to set one up myself and analyse the activity first hand.

# **Architecture & Deployment Overview**

### <u>Environment</u>

To host the Tpot instance, I needed to find a cloud provider. I’d seen a lot of promotional offers online where new users get free credits to try out different platforms, which is what eventually led me to DigitalOcean, as they offer $200 in credit for the first 60 days.

After browsing through the available droplets (VMs) on DigitalOcean, the largest instance I could run within the credit limit was a 4 core machine with 8GB of RAM and 120GB of storage. This met Tpot's minimum system requirements, with memory usage sitting on the higher side at idle, which was fine for my use case.

| Component      | Details                |
| -------------- | ---------------------- |
| Cloud Provider | DigitalOcean           |
| OS             | Ubuntu 22.04 LTS (x64) |
| vCPUs          | 4 vCPUs                |
| Memory         | 8 GB RAM               |
| Storage        | 120 GB SSD             |
| Region         | London                 |

### <u>Key Deployment Steps</u>

As mentioned earlier, I went with Ubuntu 22.04 LTS as it’s a supported distro for Tpot. Once the system was up and fully updated, I created a user called John as it’s a fairly common username, and I was curious to see how often it would show up in automated login attempts.

From there, I switched into the home directory of John, pulled the official Tpot repository from Github, and ran the installer script. 

Before installing Tpot, SSH access was set up using a strong password. However, after the installation completed and the system rebooted, SSH was automatically moved off the default port 22 to 64295, with access requiring both a password and an SSH key. 

### <u>Tpot Honeypot Stack</u>

Tpot offers a wide variety of honeypots that can be deployed to capture different types of attacker behaviour. Below are a few examples: 

- **Cowrie** – An SSH/Telnet honeypot used to capture login attempts and interactive shell activity.
    
- **Log4Pot** – A honeypot designed to capture exploitation attempts targeting the Log4Shell vulnerability (CVE-2021-44228).
    
- **Mailoney** – An SMTP honeypot used to capture and log email-based attacks.
    
- **Dionaea** – A malware focused honeypot designed to capture exploit payloads across services such as SMB and FTP.
    
- **Heralding** – A credential harvesting honeypot that emulates multiple authentication services, including FTP, SMTP, and HTTP.

# **Honeypot Telemetry**

I deployed the honeypot around midnight on **2 December 2025** and let it run until **9 December 2025**. After letting it run for a week, I went back to review what it had picked up, and the built in ELK stack made it easy to dig through the logs and understand the activity. It also comes with dashboards showing some useful stats, which are shown below.

### <u>Honeypots</u>

Over the week-long run, the logs showed that the three most targeted honeypots were 
**Honeytrap**, **Cowrie**, and **SentryPeer**.

1. **Honeytrap** is a generic network honeypot that listens on multiple TCP ports and captures incoming connection attempts, making it effective for collecting large volumes of scanning and probing activity.
2. **Cowrie** is an SSH and Telnet honeypot designed to capture brute-force login attempts and record attacker interaction once a connection is established.
3. **SentryPeer** focuses on detecting peer-to-peer style scanning and exploitation behaviour, commonly associated with automated botnet activity.

![alt text](Honeypots-1.png)

### <u>Attack Graph</u>

There’s also an attack graph that shows where the source IPs originated and the activity is fairly evenly spread across the world, with the top source countries being:
1. Netherlands
2. United states
3. Singapore
4. Germany 
5. Brazil

![alt text](<Attack Graph-1.png>)

### <u>Attacker AS/Ns</u> 

Looking further into where attackers were hosting their machines, the ASN data showed that a large portion of the activity was coming from cloud and VPS providers. The most popular ASN resolves to Alsycon B.V. which is a hosting provider based in the Netherlands, followed by several large cloud platforms. Which is expected as cloud providers make it easy to spin up and tear down machines quickly, which suits automated scanning activates. 

![alt text](ASN-1.png)


### <u>Most Guessed Usernames and Passwords</u>

Looking through the most guessed username and passwords, a lot of what shows up are common default accounts for linux, along with usernames linked to known services like databases and web apps (ftp, postgres, nginx). The passwords follow the same trend, mostly made up of simple and familiar patterns which you would expect to see in basic wordlist attacks rather than anything targeted.

![alt text](<Usernames and Passwords-1.png>)

### <u>CVE Exploitation</u>

Also, a tool called Suricata is installed as part of Tpot, which acts as a network security monitoring tool and provides some interesting data. In this case, a top 10 list of CVE exploits attempted on the droplet. 

1. **CVE-2019-12263 / CVE-2019-12261 / CVE-2019-12260 / CVE-2019-12255**  
    These CVEs are all related to older web application vulnerabilities and tend to show up together, suggesting automated scanners are probing for multiple known weaknesses.
2. **CVE-2020-11910**  
    This CVE is a remote code execution vulnerability in **Apache OFBiz**
3. **CVE-2020-11900**  
    This CVE is a directory traversal vulnerability in **Apache OFBiz** which can expose sensitive files if the application is misconfigured.

![alt text](CVE-1.png)


# **Closing Summary**

Overall, this was a solid week long project and a good way to see what actually hits an internet facing system. If I were to do it again, I'd probably look into LLM based honeypots like _Beelzebub_ or _Galah_, as they can respond dynamically to attacks and potentially lead to more interesting findings but that’s not something I could easily run on a typical cloud setup.


