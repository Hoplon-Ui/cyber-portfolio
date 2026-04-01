
#Breaking In and Locking Down
**Advanced Brute Force Exploitation and Fail2ban Mitigation**

**Objective:** To design an isolated virtualized environment to perform penetration testing on a vulnerable web application, followed by a comprehensive defensive analysis and remediation implementation.



## Project Overview


This report explores web application security through practical, hands-on simulations within an isolated lab environment. The primary objective of this project is to test the vulnerability of a web application against a **Brute Force attack**, illustrating how automated credential testing can be leveraged to compromise a login page and bypass standard authentication mechanisms, such as Anti-CSRF tokens. 

Beyond demonstrating the offensive execution of the attack (Red Team), the report heavily focuses on the subsequent defensive analysis (Blue Team) and the **implementation of robust security systems**. A comprehensive breakdown is provided to understand the intrusion through server logs, followed by actionable remediation strategies-such as architectural changes, account lockout policies, and network-level blocking-designed to permanently mitigate the vulnerability and secure the infrastructure.

## 1. Lab Infrastructure

The testing infrastructure was provisioned using Oracle VirtualBox to establish a secure, isolated laboratory environment. To ensure that the virtualized assets could communicate securely without exposing or interfering with the underlying host network, a dedicated NAT (Network Address Translation) architecture was implemented. This configuration successfully translates internal private IP addresses, allowing outbound internet access while keeping the internal engagement network strictly segmented and hidden from external view.


| Team | Role | Operating System | Network | IP Address | Target Application |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 🔴 **Red Team** | *Attacker* | Kali Linux (Version "2025.4") | NAT Network | `10.0.2.15` | N/A |
| 🔵 **Blue Team** | *Target* | Ubuntu Server (24.04.4 LTS) | NAT Network | `10.0.2.3` | **DVWA** (deployed via Docker) |

To replicate a modern web application deployment, the target service was containerized. Docker was installed on the Ubuntu Server host, and the Damn Vulnerable Web App (DVWA) container was deployed and explicitly bound to port 80:

```console {.ubuntu}
vboxuser@Ubuntu:~$ sudo apt install docker.io -y
vboxuser@Ubuntu:~$ sudo docker run -d -p 80:80 --name dvwa vulnerables/web-dvwa
```

Final environmental validation was conducted to confirm the network topology; successful ICMP echo requests and HTTP connection tests confirmed proper bi-directional routing between the Kali Linux attack system and the DVWA target server.




## 2. Attack Simulation

### Red Team Execution

The first phase of the engagement focused on Red Team operations, specifically aiming to gain unauthorized access via a brute force attack. Initial footprinting and reconnaissance were conducted using Nmap to identify open ports and running services.


=== "Command"
    ```console {.kali}
    kali@kali:~$ nmap -sV -sC 10.0.2.3
    ```

=== "Output"
    ```text
    Starting Nmap 7.95 ( [https://nmap.org](https://nmap.org/) ) at 2026-03-07 10:57 EST
    Nmap scan report for 10.0.2.3
    Host is up (0.00015s latency).
    Not shown: 999 closed tcp ports (reset)
    PORT   STATE SERVICE VERSION
    80/tcp open  http    Apache httpd 2.4.25 ((Debian))
    | http-cookie-flags:
    |   /:
    |     PHPSESSID:
    |_      httponly flag not set
    | http-title: Login :: Damn Vulnerable Web Application (DVWA) v1.10 *Develop...
    |*Requested resource was login.php
    | http-robots.txt: 1 disallowed entry
    |*/
    |_http-server-header: Apache/2.4.25 (Debian)
    MAC Address: 08:00:27:93:D1:7B (PCS Systemtechnik/Oracle VirtualBox virtual NIC)

    Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
    Nmap done: 1 IP address (1 host up) scanned in 19.61 seconds
    ```


By executing the command nmap, the scan revealed an open HTTP port (80) running Apache httpd version 2.4.25 (Debian). Identifying this specific Apache version served as a critical reconnaissance step, as it allowed for targeted research into known vulnerabilities.

For this experiment, the objective was to perform a brute-force attack against the login form located at the  `/vulnerabilities/brute/` endpoint. Before launching an automated attack, a preliminary analysis of the application's source code was conducted to understand the underlying authentication mechanism and identify any implemented defensive controls.    


```html
<form action="#" method="POST">
Username:<br>
<input type="text" name="username"><br>
Password:<br>
<input type="password" autocomplete="off" name="password"><br>
<br>
<input type="submit" value="Login" name="Login">
<input type="hidden" name="user_token" value="5208856de7af3784af1d449162fdbf90">
</form>
```





Analysis of the HTML form revealed the presence of an Anti-CSRF token (`user_token`), implemented as a hidden input field. This security measure dynamically generates a unique token for each session state, actively preventing standard automated credential stuffing. To bypass this mechanism, Burp Suite was utilized to intercept the initial authentication request and route it to the Intruder module, allowing for advanced attack configuration.



<a href="#burp-screenshot_1">
  <img src="assets/p_poc_1_def.png" alt="Click to enlarge Burp Suite screenshot" style="border-radius: 15px; width: 100%; box-shadow: 0 4px 8px rgba(0,0,0,0.2);">
</a>

<a href="#_" class="lightbox" id="burp-screenshot_1">
  <span class="close-btn">&times;</span>
  <img src="assets/p_poc_1_def.png" alt="Full size Burp Suite screenshot">
</a>


To successfully automate the brute-force attack, the dynamic Anti-CSRF token must be fetched and updated for every single login attempt. This was achieved by configuring a Macro within Burp Suite's Project Options. The macro is engineered to send a preliminary GET request to the target page, effectively extracting the fresh `user_token` value from the HTTP response immediately before the Intruder executes the payload injection.

<a href="#burp-screenshot_2">
  <img src="assets/p_poc_2_def.png" alt="Click to enlarge Burp Suite screenshot" style="border-radius: 15px; width: 100%; box-shadow: 0 4px 8px rgba(0,0,0,0.2);">
</a>

<a href="#_" class="lightbox" id="burp-screenshot_2">
  <span class="close-btn">&times;</span>
  <img src="assets/p_poc_2_def.png" alt="Full size Burp Suite macro screenshot">
</a>


Within the macro's configuration, a custom parameter definition is required to accurately parse the server's HTTP response. The user_token parameter is explicitly configured to target the hidden HTML input field, allowing Burp Suite to automatically isolate and extract the newly generated token value from the pre-flight request.



<a href="#burp-screenshot_3">
  <img src="assets/p_poc_3_def.png" alt="Click to enlarge Burp Suite screenshot" class="thumbnail-screenshot-standard">
</a>

<a href="#_" class="lightbox" id="burp-screenshot_3">
  <span class="close-btn">&times;</span>
  <img src="assets/p_poc_3_def.png" alt="Full size Burp Suite macro screenshot">
</a>



Once the token extraction mechanism is configured, a Session Handling Rule is implemented to operationalize the macro. This rule instructs Burp Suite to execute the macro prior to each payload injection and dynamically updates the user_token parameter within the active request. To prevent interference with standard proxy traffic, the scope of this rule is strictly confined to the Intruder module.

<a href="#burp-screenshot_4">
  <img src="assets/p_poc_4_def.png" alt="Click to enlarge Burp Suite screenshot" style="border-radius: 15px; width: 100%; box-shadow: 0 4px 8px rgba(0,0,0,0.2);">
</a>

<a href="#_" class="lightbox" id="burp-screenshot_4">
  <span class="close-btn">&times;</span>
  <img src="assets/p_poc_4_def.png" alt="Full size Burp Suite macro screenshot">
</a>

In the Intruder's Positions tab, the attack type was set to Sniper. A critical configuration requirement for successfully bypassing Anti-CSRF tokens is the adjustment of the Resource Pool. The maximum concurrent requests were strictly limited to 1. Executing parallel requests would cause the server to issue overlapping tokens, leading to race conditions and token mismatches that would instantly invalidate the attack process.



<a href="#burp-screenshot_5">
  <img src="assets/p_poc_5_def.png" alt="Click to enlarge Burp Suite screenshot" style="border-radius: 15px; width: 100%; box-shadow: 0 4px 8px rgba(0,0,0,0.2);">
</a>

<a href="#_" class="lightbox" id="burp-screenshot_5">
  <span class="close-btn">&times;</span>
  <img src="assets/p_poc_5_def.png" alt="Full size Burp Suite macro screenshot">
</a>


The Payloads tab was configured to utilize a "Simple list" payload type. A custom dictionary containing potential passwords was loaded into the payload options. This list serves as the input for the Sniper attack, sequentially injecting each string into the marked password position during the execution.


<a href="#burp-screenshot_6">
  <img src="assets/p_poc_6_def.png" alt="Click to enlarge Burp Suite screenshot" class="thumbnail-screenshot-standard">
</a>

<a href="#_" class="lightbox" id="burp-screenshot_6">
  <span class="close-btn">&times;</span>
  <img src="assets/p_poc_6_def.png" alt="Full size Burp Suite macro screenshot">
</a>

Upon executing the attack, the Intruder results table clearly indicates the successful compromise of the target account. While failed authentication attempts resulted in standard HTTP 200 responses with identical content lengths (4790 bytes), the payload containing the valid password (`password`) generated a distinct response length (4828 bytes). This clear anomaly in the response length confirms the successful login and the complete bypass of the Anti-CSRF defense.


<a href="#burp-screenshot_7">
  <img src="assets/p_poc_7_def.png" alt="Click to enlarge Burp Suite screenshot" style="border-radius: 15px; width: 100%; box-shadow: 0 4px 8px rgba(0,0,0,0.2);">
</a>

<a href="#_" class="lightbox" id="burp-screenshot_7">
  <span class="close-btn">&times;</span>
  <img src="assets/p_poc_7_def.png" alt="Full size Burp Suite macro screenshot">
</a>



### Blue Team Analysis

Following the Red Team's execution, the Blue Team analyzed the Apache access logs directly from the DVWA Docker container to detect and understand the intrusion. To retrieve the most recent events, the native Docker logging mechanism was utilized:

```console {.ubuntu}
vboxuser@Ubuntu:~$ sudo docker logs --tail 100 dvwa
```

The log extraction revealed a clear pattern indicative of an automated brute-force attack successfully bypassing the Anti-CSRF mechanisms.

**Key Findings from Log Analysis:**

```apache
10.0.2.15 - - [08/Mar/2026:11:14:03 +0000] "GET /login.php HTTP/1.1" 200 1049 "-" ...
10.0.2.15 - - [08/Mar/2026:11:14:03 +0000] "GET /vulnerabilities/brute/?username=admin&password=try&Login=Login&user_token=9fcaa8... HTTP/1.1" 200 1860 ...
10.0.2.15 - - [08/Mar/2026:11:14:06 +0000] "GET /login.php HTTP/1.1" 200 1049 "-" ...
10.0.2.15 - - [08/Mar/2026:11:14:06 +0000] "GET /vulnerabilities/brute/?username=admin&password=letmein&Login=Login&user_token=559c8... HTTP/1.1" 200 1861 ...
10.0.2.15 - - [08/Mar/2026:11:14:08 +0000] "GET /vulnerabilities/brute/?username=admin&password=12345&Login=Login&user_token=d3524... HTTP/1.1" 200 1858 ...
10.0.2.15 - - [08/Mar/2026:11:14:11 +0000] "GET /vulnerabilities/brute/?username=admin&password=password&Login=Login&user_token=1bce7... HTTP/1.1" 200 1876 ...
10.0.2.15 - - [08/Mar/2026:11:14:12 +0000] "GET /vulnerabilities/brute/?username=admin&password=qwerty&Login=Login&user_token=0530c... HTTP/1.1" 200 1860 ...
```


**Automated Request Pattern**: The logs show the attacker's IP (10.0.2.15) executing rapid, sequential requests. The strict alternation between GET /login.php and GET /vulnerabilities/brute/ confirms the use of an automated tool utilizing a macro to fetch a valid user_token prior to payload injection.

**Cleartext Data Exposure (CWE-598)**: A critical architectural flaw is the application's reliance on the HTTP GET method for the authentication endpoint. As a result, highly sensitive data-specifically the targeted username (admin) and the entire dictionary of attempted passwords-was recorded in cleartext directly within the server logs.

**Confirmation of Compromise**: By analyzing the HTTP response lengths, the Blue Team can definitively identify the compromised credential. While failed attempts returned an average response size of ~1860 bytes, the request containing password=password generated an anomalous response size of 1876 bytes. This validates that the attacker successfully bypassed the token restriction and breached the admin account.

### Mitigation Strategies

To effectively secure the authentication endpoint against automated brute-force attacks and prevent the exposure of sensitive credentials, the following mitigation strategies must be implemented:

**1. Transition to HTTP POST Method (Fix for CWE-598)**
The most critical architectural fix is to migrate the authentication form from using the HTTP `GET` method to the HTTP `POST` method. Unlike `GET`, which appends parameters to the URL string, the `POST` method encapsulates sensitive data (like usernames and passwords) within the body of the HTTP request. This immediately prevents credentials from being logged in cleartext by web servers, proxies, or stored in user browser histories.

**2. Implementation of Account Lockout Policies**
While Anti-CSRF tokens successfully prevent Cross-Site Request Forgery, they are not designed to stop credential stuffing or brute-force attacks. The application must enforce strict account lockout mechanisms. For example, temporarily locking an account or progressively increasing the time delay between login attempts after a threshold of 3 to 5 failed logins. 

**3. Network-Level Blocking (Fail2ban)**
To complement application-level defenses, implementing an Intrusion Prevention System (IPS) like **Fail2ban** provides robust defense-in-depth. Fail2ban dynamically monitors server authentication logs (e.g., `/var/log/apache2/access.log` or specific application logs) for repeated failed login patterns. Once a predefined threshold is breached by a specific IP address, Fail2ban automatically updates the system's firewall rules (e.g., iptables) to drop all network traffic from the attacker's IP, effectively neutralizing automated tools like Burp Suite Intruder at the network layer before they reach the web application.

**4. Implementation of a Robust CAPTCHA**
Integrating a robust, behavior-based CAPTCHA on the login page will further hinder automated attacks. A CAPTCHA validates human interaction without relying solely on tokens, rendering automated macro-based fetching ineffective for continuous payload injection.

## 3. Fail2ban Deployment

Among the mitigation strategies discussed previously, we opted to implement Fail2ban to establish an active network defense layer. This automated intrusion prevention system will monitor the Docker container's authentication logs to dynamically block IP addresses exhibiting malicious behavior, such as brute-force attacks.





```console {.ubuntu}
vboxuser@Ubuntu:~$ sudo apt update 
vboxuser@Ubuntu:~$ sudo apt install fail2ban -y
```

To enable Fail2ban to accurately identify brute-force attempts targeting the application, it is necessary to configure a custom filter.


```console {.ubuntu}
vboxuser@Ubuntu:~$ sudo nano /etc/fail2ban/filter.d/dvwa-brute.conf
```

The filter configuration utilizes the `failregex` parameter to define a specific regular expression pattern. The string `^.*"log":"<HOST> - - .GET /vulnerabilities/brute/.` instructs Fail2ban to match log entries where an HTTP GET request is made to the vulnerable login endpoint. The special `<HOST>` tag dynamically extracts the attacker's IP address from the log, which is essential for applying subsequent firewall blocks.

```toml
[Definition]
failregex = ^.*"log":"<HOST> - - .GET /vulnerabilities/brute/.
ignoreregex =
```

Since the target environment is a headless server distribution without a graphical user interface or standard copy-paste functionality, locating and inserting the complex Docker log path manually is highly prone to errors. To bypass this, we escalate to root privileges (`sudo su`) to bypass directory restrictions and use a wildcard search to locate the specific JSON log file. The output is then redirected into a temporary text file (`path.txt`), allowing us to easily read and insert the exact path into the Fail2ban configuration file without manual typing.

```console {.ubuntu}
vboxuser@Ubuntu:~$ sudo su
root@Ubuntu:/home/vboxuser# ls /var/lib/docker/containers/*/*-json.log > path.txt
root@Ubuntu:/home/vboxuser# nano /etc/fail2ban/jail.local
```

The `jail.local` file defines the strict rules of engagement for this defensive measure:

* **enabled**: Activates the specific jail.
* **port**: Specifies the network ports (HTTP and HTTPS) to which the firewall ban will apply.
* **filter**: Links the jail to the custom `dvwa-brute` filter defined earlier.
* **logpath**: Defines the absolute path to the Docker container's JSON log file that Fail2ban will monitor.
* **maxretry**: Sets the maximum number of failed authentication attempts (5) allowed before triggering a ban.
* **findtime**: Defines the time window (86,400 seconds, or 24 hours) during which the failed attempts must occur. A large window mitigates potential timezone mismatches between the host and the isolated Docker container.
* **bantime**: Specifies the duration of the network-level ban applied to the malicious IP address (3,600 seconds, or 1 hour).
* **backend**: The `polling` mechanism forces Fail2ban to actively and periodically check the file for modifications. This is crucial for containerized environments, as Docker logs may not trigger standard operating system file modification events.




```toml
[dvwa-brute]
enabled = true
port = http,https
filter = dvwa-brute
logpath = "/var/lib/docker/containers/<CONTAINER_ID>/<CONTAINER_ID>-json.log"
maxretry = 5
findtime = 86400
bantime = 3600
backend = polling
```

After restarting the Fail2ban service to apply the new configurations, we simulated a live attack by executing a series of failed login attempts against the target application. As expected, upon reaching the strict threshold of 5 failed logins (`maxretry = 5`), Fail2ban actively severed our connection. Executing the status command afterward confirmed the successful defensive action. The output clearly demonstrates that the system detected the anomalous behavior and immediately enforced a network-level ban, explicitly isolating the attacker's IP address (`10.0.2.15`) within the 'Banned IP list'. This validates that the threat has been effectively neutralized at the network layer before it could further impact the application.

=== "Command"
    ```console {.ubuntu}
    vboxuser@Ubuntu:~$ sudo systemctl restart fail2ban
    vboxuser@Ubuntu:~$ sudo fail2ban-client status dvwa-brute
    ```

=== "Output"
    ```text
    Status for the jail: dvwa-brute
    |- Filter
    |  |- Currently failed: 1
    |  |- Total failed:     28
    |  `- File list:        /var/lib/docker/containers/f147...b7f/f147...b7f-json.log
    `- Actions
    |- Currently banned: 1
    |- Total banned:     1
    `- Banned IP list:   10.0.2.15
    ```



This engagement successfully demonstrated the critical need for a defense-in-depth architecture. While application-layer vulnerabilities and architectural flaws allowed for initial credential compromise, the subsequent implementation of active network-layer controls (Fail2ban) established an automated, resilient barrier against future automated intrusion attempts.






