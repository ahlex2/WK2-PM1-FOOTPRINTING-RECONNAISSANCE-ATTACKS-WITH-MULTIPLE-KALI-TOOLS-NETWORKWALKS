# WK2-PM1-FOOTPRINTING-RECONNAISSANCE-ATTACKS-WITH-MULTIPLE-KALI-TOOLS-NETWORKWALKS
Reconnaissance (also called as footprinting) is the first step in any real attack or security test. Before touching a target, an attacker quietly collects as much public information about it as possible. This includes who owns the domain, its real IP address, the hosting provider, the web technologies it runs, its DNS and mail records.
In this lab you will footprint the live website networkwalks.com using six built-in Kali Linux tools:
whois, whatweb, nslookup, curl, wafw00f and dnsrecon. Each tool reveals a different piece of the
target, and together they build a full profile of it.
Run whois to find the domain registration details.
<img width="1287" height="750" alt="image" src="https://github.com/user-attachments/assets/ea49e60f-2b8d-4b00-8b5f-93f96090a38e" />

<img width="1277" height="754" alt="image" src="https://github.com/user-attachments/assets/a23c3491-65f4-4f60-aea6-6404286726b0" />
Run whatweb to fingerprint the web technologies.

<img width="1249" height="757" alt="image" src="https://github.com/user-attachments/assets/c70cd346-aeb7-4bad-8828-e4f0bd1d816b" />
Run nslookup to resolve the domain to its IP address.

<img width="1288" height="394" alt="image" src="https://github.com/user-attachments/assets/1d1e39e2-4e0c-4412-8476-48d7f5f29f5f" />
Run curl -I to read the HTTP response headers.

<img width="1238" height="573" alt="image" src="https://github.com/user-attachments/assets/7200c21a-7109-4b25-bb1a-723059848801" />
Run wafw00f to detect a Web Application Firewall.
<img width="1276" height="570" alt="image" src="https://github.com/user-attachments/assets/c8bed36d-96e0-4a5f-b466-7bbe5c9f1124" />
Run dnsrecon to enumerate all DNS records.
<img width="1259" height="609" alt="image" src="https://github.com/user-attachments/assets/ff870de3-7350-46fa-840c-1757b0096cd9" />
WHY FOOTPRINTING MATTERS?
A digital footprint is the trial of information we leave behind when using the internet.
