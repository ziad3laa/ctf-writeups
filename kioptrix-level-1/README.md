# Kioptrix Level 1 — Penetration Testing Report

Full report as PDF: [kioptrix-level-1.pdf](kioptrix-level-1.pdf)

## Executive Summary

The idea is that we have a machine we will use as a target, called Kioptrix Level 1. We work on SMB, so we scan the port and then try to get the SMB version. After that we look for any exploit, and then we try to gain access to it.

## Scope and Target Information

Our task was to scan the SMB port and gain access to it. That port was 139, which is the port SMB listens on.

Target: Kioptrix Level 1 — 192.168.1.129

Attacker machine: Kali Linux — 192.168.1.41

## Reconnaissance & Port Scanning

We ran `sudo netdiscover` to look for the IP on the network, and found that 192.168.1.129 is the IP of the Kioptrix.

Then we scanned the port to see whether it is open or closed, and whether the version would show.

```
nmap -p 139 192.168.1.129 -sV
```

The `-sV` flag is the part that asks for the version, so if the port answered we would know straight away what we were dealing with.

![Figure 1](images/01.png)

*Figure 1*

## SMB Enumeration

We got the version in two ways.

The first with Wireshark. We opened Wireshark and ran:

```
smbclient -L //192.168.1.129 -N
```

Then we went into Wireshark, opened SMB, then Session Setup AndX Response, and found that the Samba version is Samba 2.2.1a. The version shows up in that response because it is the server's reply during session setup, and it is where the server names its own version.

The second with ngrep. We ran:

```
sudo ngrep -i -d eth0 tcp.port 139
```

The traffic that showed was from 192.168.1.41 going to 192.168.1.129 on port 139. We opened another tab with:

```
smbclient -L //192.168.1.129 -N
```

and found that both showed the same version.

![Figure 2](images/02.png)

*Figure 2*

![Figure 3](images/03.png)

*Figure 3*

## Vulnerability Identification

We opened Google and searched for Samba and the version, and the CVE came up. We took the CVE and entered it in msfconsole:

```
search CVE-2003-0201
```

Four modules came up, and we chose the Linux one, because the target is a Linux machine. It is a critical vulnerability.

![Figure 4](images/04.png)

*Figure 4*

![Figure 5](images/05.png)

*Figure 5*

## Exploitation Methodology

We ran `show options`, then set `rhost` to the IP of the Kioptrix and `lhost` to the IP of the Kali. Then we ran it, and noticed that reverse TCP did not work, so we used bind TCP. Reverse TCP has the target connect back to us, and that connection did not come through. Bind TCP makes the target open the session on the port we are working on, so the connection goes the other way, from us to the target, and that worked. Then we ran `whoami`, and it said root. So we gained root access.

![Figure 6](images/06.png)

*Figure 6*

![Figure 7](images/07.png)

*Figure 7*

![Figure 8](images/08.png)

*Figure 8*

![Figure 9](images/09.png)

*Figure 9*

![Figure 10](images/10.png)

*Figure 10*

![Figure 11](images/11.png)

*Figure 11*

## Proof of Access

![Figure 12](images/12.png)

*Figure 12*

## Findings & Recommendations

Finding: Samba 2.2.1a is vulnerable to CVE-2003-0201, and it can be reached without any authentication.

Recommendation: upgrade Samba to a newer version.

## Conclusion

In the end we gained root access on this machine. For the server owner this means anyone on the network can control the machine completely without a username or password, so the Samba version has to be upgraded.
