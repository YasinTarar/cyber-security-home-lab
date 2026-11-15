# My cyber security home lab

I use VirtualBox to run Kali Linux, Metasploitable 2, Ubuntu Server and Bitnami WordPress on my laptop. I started by checking which machines I could reach from Kali. Nmap showed me which services were listening, then I used Nessus Essentials to look for known vulnerabilities on Metasploitable 2.

## Ubuntu server project

I wanted to know which services my Ubuntu server actually needed. Apache made sense while I was testing web traffic, but once that test was finished I could close port 80 and keep SSH available. I checked the change from a second VM and compared the Lynis reports before and after.

[Ubuntu server hardening, performance and Docker](projects/ubuntu/README.md)

## Other work

My [scan screenshots](screenshots/README.md) cover the original home lab. I also keep [notes on my web security tests](https://github.com/YasinTarar/owasp-top-10-notes). Next I want to use Python to automate some of the checks I repeat, and learn more about C and how reported vulnerabilities translate into exploits.
