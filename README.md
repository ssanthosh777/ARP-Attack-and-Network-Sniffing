# ARP-Attack-and-Network-Sniffing
# Explore Network Sniffing and ARP Attacks
```
NAME: SANTHOSH S
REG.NO: 212224100052
```
# AIM:

To explore network sniffing and ARP Attacks

## STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:


### Step 3:
Open terminal and try execute some kali linux commands

## ARP Attacks:  
ARP spoofing: A hacker sends fake ARP packets that link an attacker's MAC address with an IP of a computer already on the LAN. 
Boot kali and Windows7 virtual machines.
In windows 7 give the command arp -a
## OUTPUT:
<img width="694" height="623" alt="Screenshot 2026-02-05 082837" src="https://github.com/user-attachments/assets/34a8f3d6-5d52-4340-b5c6-90c7e20818e0" />


From kali linux issue the command :
sudo arpspoof -i eth0 -t <target system> <gateway>
## OUTPUT:
<img width="1631" height="1103" alt="Screenshot From 2026-02-06 08-23-35" src="https://github.com/user-attachments/assets/5f1c4a11-5360-4063-bab2-f762902f1bef" />


 <b>dsniff: In Metasploit open the ftp console as below. Also you can try other ftp websites ftp.vim.org</b>
## OUTPUT:
<img width="825" height="455" alt="Screenshot 2026-02-06 211209" src="https://github.com/user-attachments/assets/fa58756f-9f87-47e6-b03e-896b91a37e4e" />




In Kali issue the following commands:
sudo dsnifff
## OUTPUT:
<img width="1119" height="252" alt="Screenshot 2026-02-06 090921" src="https://github.com/user-attachments/assets/66c8b168-85f8-4481-8646-a44970307be7" />



<b>Invoke the wireshark and examine the various menus  and controls of the tool:</b>
## OUTPUT:
<img width="1684" height="636" alt="Screenshot 2026-02-06 204431" src="https://github.com/user-attachments/assets/89b21e77-6dd4-4e10-adf8-45f04dd91f87" />
<img width="1532" height="763" alt="Screenshot 2026-02-06 204444" src="https://github.com/user-attachments/assets/a9f7dfcb-5382-4ccc-a39d-0a8ef492895c" />



## RESULT:
The kali linux tools for ARP Attack and Network Sniffing were identified successfully
