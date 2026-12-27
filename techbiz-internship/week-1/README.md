# Week 1: the basics and your lab

[Back to the main guide](../README.md)

## Task 1: Introduction to ethical hacking

**Goal:** understand what ethical hacking is before touching any tool.

**Steps**

1. Learn the CIA triad and think of one real example for each part:
   - **Confidentiality:** only the right people can see the data
   - **Integrity:** the data has not been changed
   - **Availability:** the data is there when you need it
2. Learn the types of hackers. The main question is whether they have permission.
   - **White hat:** has permission and helps people
   - **Black hat:** no permission, for personal gain
   - **Grey hat:** no permission, but not always for bad reasons. It is usually still illegal.
3. Learn the 5 phases: Reconnaissance, Scanning, Gaining Access, Maintaining Access, Covering Tracks.
4. Know the difference: a vulnerability assessment **finds** weaknesses, and a penetration test also tries to **exploit** them.

**Rooms**

- [Offensive Security Intro](https://tryhackme.com/room/offensivesecurityintroc101): you attack a fake bank. Use the tool in the room to look for hidden pages, open the page it finds in the browser, and follow the task until a message appears.
- [Pentesting Fundamentals](https://tryhackme.com/room/pentestingfundamentals): read about how testers work, and black box, white box and grey box testing. Then do the practical at the end.
- [Careers in Cyber](https://tryhackme.com/room/careersincyber): read about the different jobs and take the quiz.

**Check yourself:** can you explain each of the 5 phases in one sentence without looking?

[My Task 1 report](task-1-intro-to-ethical-hacking.pdf)

## Task 2: Networking basics

**Goal:** understand how computers find and talk to each other.

**Steps**

1. Find your private IP address. On Windows run `ipconfig`. On Linux run `ip a`.
2. Learn the difference: an IP address can change, while a MAC address belongs to the network card. A MAC address can still be faked.
3. Write out the 7 OSI layers with one example for each.
4. Make a table of common ports: 21 FTP, 22 SSH, 23 Telnet, 25 SMTP, 53 DNS, 80 HTTP, 110 POP3, 143 IMAP, 443 HTTPS.
5. Write 3 differences between TCP and UDP.

**Rooms**

- [What is Networking?](https://tryhackme.com/room/whatisnetworking): in the hotel Wi-Fi lab only one person has paid. Think about how the router decides who to let through, then change that detail on the other device. In the ping lab, ping the address the task gives you.
- [Introductory Networking](https://tryhackme.com/room/introtonetworking): covers the OSI model and tools such as ping, traceroute, whois and dig. Try each one in the terminal.
- [Networking Concepts](https://tryhackme.com/room/networkingconcepts): you talk to a web server by hand. Replace `MACHINE_IP` with the address in the room, type the two lines after it connects, then press Enter twice:

  ```
  telnet MACHINE_IP 80
  GET / HTTP/1.1
  Host: telnet.thm
  ```

**Check yourself:** why is HTTPS safer than HTTP?

[My Task 2 report](task-2-networking-basics.pdf)

## Task 3: Build your lab

**Goal:** get Kali Linux running safely inside your computer.

**Steps**

1. Download and install [VirtualBox](https://www.virtualbox.org).
2. From [kali.org](https://www.kali.org/get-kali/), choose **Virtual Machines** and download the VirtualBox image.
3. Extract the file. You will see a `.vbox` file and a `.vdi` file.
4. In VirtualBox click **Machine > Add** and choose the `.vbox` file.
5. Start Kali and log in. The login details are on the Kali website.
6. Open the terminal and run:

   ```bash
   whoami
   ip a
   sudo apt update
   ```

   `whoami` shows your user, `ip a` shows your network addresses, and `sudo apt update` refreshes the list of software. When `sudo` asks for your password, nothing shows as you type. That is normal.

**Room:** start [Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1). To find text inside a file, use `grep "word" filename`.

[My Task 3 report](task-3-virtualbox-and-kali-setup.pdf)
