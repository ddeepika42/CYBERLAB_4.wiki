## a) Explain the subnet and use the NMAP Command to scan the services for the whole subnet.
* The Segment of a network that has been divided into smaller networks, each having a distinct IP address range, is known as a "subnet". 
* Based on the subnet enhancing network performance, security, and management is the goal of this. 
* The network managers can create smaller subnetworks within a larger network by using subnetting (i.e) used to organize devices with comparable features or security needs.


**VICTIM**

![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/660fdb41-31c5-40e4-b81e-9a09b38022dc)

**ATTACKER**

![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/f78b7631-84c2-4d11-9842-0deba4c6f26a)

## b) What is a firewall,andmention its types. Use the NMAP command to detect that a firewall protects the host.
* A firewall is a network security device or software application that monitors and controls incoming and outgoing network traffic based on predetermined security rules.
* It acts as a barrier between a trusted internal network and untrusted external networks, such as the internet, to prevent unauthorized access, malicious activities, and data breaches.

**VICTIM**

![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/524f51b4-75f1-47df-8236-6108b0ce81d2)

**ATTACKER**

The nmap -sS <ip> command performs a TCP SYN scan on the specified IP address or hostname.

![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/31d93185-9c59-4d23-9ad6-9eb06b866dba)

## c) Use the NMAP command to scan a network and determinewhich devices are running.
The nmap -sn command is used to perform a "Ping Scan" or a "Ping Sweep". It is also known as a "Host Discovery" scan in Nmap. 

**ATTACKER**

![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/39106885-2ddc-4fe4-a687-154c8e8d3600)

## d) What are vertical and horizontal scanning?
* **Vertical scanning** also known as service scanning, involves scanning a single host for all the open ports and services that are running on it. This approach allows for a detailed analysis of the individual host, including the versions of services running, operating system, and other relevant information.

* **Horizontal scanning** also known as port scanning, involves scanning multiple hosts for a specific open port or set of ports. This approach allows for a quick overview of the network or hosts that may have a Specific service or vulnerability present.

## e) Use the NMAP command to scan multiple hosts. [HINT: Add hosts into a file and scan it.

**ATTACKER**

/etc/hosts

![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/38bb88ae-7bb6-48c9-992b-8ae1ca5d33ee)

![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/33f045e3-3b74-4201-b3e5-b3d199534577)

## f) Use NMAP commands to export the output inXML format.
The -oX flag in Nmap is used to specify the format for saving the scan results in XML format.
![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/65602559-5afe-4976-a37c-91e0006469c7)

## g) Use the NMAP command to get OS information about a host.
 
The nmap -O command is used to enable operating system detection during a network scan. 

![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/bc70d3bc-381d-48fd-8c2a-cae06929e673)

## h) Explain ping sweeping and Perform ping sweeping using Nmap
Ping Sweep is a network reconnaissance technique used to determine which IP addresses are alive and responsive on a network. It involves sending a series of ICMP echo request messages, also known as pings, to a range of IP addresses, usually in a sequential order, to identify which ones are available and can be reached. Ping sweeping is often used by network administrators to identify active hosts on a network and to map the network

## The nmap -sn command is used to perform a "Ping Scan" or "Host Discovery" scan using Nmap

![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/10bbc2f7-3533-4e0b-8968-7853960405b5)

## 1.What is a web application firewall? How do you use Nmap to detect a WAF? Perform WAF fingerprintdetection using NMAP.
* A web application firewall (WAF) is a firewall that monitors, filters and blocks data packets as theytravel to and from a website or web application.

* A WAF can be either network-based, host-based or cloud-based and is often deployed through a reverse proxy and placed in front of one or more websites or applications.

* Running as a network appliance, server plugin or cloud service, the WAF inspects each packet and uses a rule base to analyze Layer 7 web application logic and filter out potentially harmful traffic that can facilitate web exploits.

The nmap --script http-waf-detect command is used to detect the presence of a Web Application Firewall (WAF) on a target web server. 

![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/5de7ab14-8475-4e6c-b3fb-cd0d3f007e71)

## 2.What is EXIF data? Try to find EXIF data of images on a website using NMAP NSE.
EXIF (Exchangeable Image File Format) data is a standard for storing metadata in image files. This metadata includes information such as the camera model, aperture settings, shutter speed, GPS coordinates, and other details about how and when the image was captured. EXIF data is embedded within the image file itself and can be accessed and viewed using various software applications and tools.

![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/a5ab7f7e-6de5-4694-b49b-737acc995674)

## 3.Use NMAP NSE to find all subdomains of the website.
All the nse scripts are loacated in /usr/share/nmap/scripts

![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/675f75d1-ff59-4675-b956-8eaa39528d47)

## 4.Perform a vulnerability scan on the target host using NMAP NSE.
The command nmap -sV --script=vuln is used to perform a service version scan (-sV) and run vulnerability detection scripts (--script=vuln) against the discovered services.

![image](https://github.com/ddeepika42/CYBERLAB_4/assets/59677495/807946be-11d4-4ca1-88a3-80af0e8a19ae)


