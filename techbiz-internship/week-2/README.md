# Week 2: Linux, network tools and a target

[Back to the main guide](../README.md)

## Task 4: Linux fundamentals

**Goal:** move around Linux using only the terminal.

**Steps**

1. Look around:

   ```bash
   whoami
   pwd
   ls -la
   ls /
   ```

2. Work with files:

   ```bash
   mkdir ~/task4
   cd ~/task4
   echo "I am learning Linux" > notes.txt
   cat notes.txt
   cp notes.txt backup.txt
   mv backup.txt renamed.txt
   rm renamed.txt
   ls -l
   ```

3. Change permissions and compare the first column before and after:

   ```bash
   ls -l notes.txt
   chmod 755 notes.txt
   ls -l notes.txt
   ```

   Read is 4, write is 2 and execute is 1. So 7 means all three, and 5 means read and execute.

4. Search and check the system:

   ```bash
   grep "Linux" notes.txt
   find ~/task4 -name "*.txt"
   df -h
   free -h
   ```

5. Install a tool:

   ```bash
   sudo apt update
   sudo apt install nmap -y
   nmap --version
   ```

**Room:** finish [Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1).

**Check yourself:** what does `chmod 644` allow?

[My Task 4 report, with a cheat sheet of 27 commands](task-4-linux-fundamentals.pdf)

## Task 5: Networking tools and subnetting

**Goal:** see how your computer reaches a website.

**Steps**

1. Check if a website is reachable. Look at the time and the packet loss.

   ```bash
   ping -c 4 google.com
   ```

2. See the path your data takes:

   ```bash
   traceroute google.com
   ```

   If you only see stars, try `sudo traceroute -I google.com`, or run `tracert google.com` in Windows. VirtualBox can hide the routers in between.

3. Find the IP address of a name:

   ```bash
   nslookup google.com
   dig google.com
   ```

   The two may give different addresses, because big websites have many servers.

4. Open a website in Firefox, then see your own connections:

   ```bash
   netstat -tun
   ```

   `ESTABLISHED` means the connection is active. Port 443 is normally HTTPS.

5. Learn subnetting with this method:
   - Host bits = 32 minus the number after the slash
   - Total addresses = 2 to the power of the host bits
   - Usable hosts = total minus 2, because the first address is the network and the last is the broadcast

   Example, `192.168.1.0/27`: 5 host bits, 32 addresses, 30 usable hosts, broadcast `192.168.1.31`.

**Rooms**

- [DNS in Detail](https://tryhackme.com/room/dnsindetail): how names become IP addresses. It is easier after using nslookup and dig.
- [HTTP in Detail](https://tryhackme.com/room/httpindetail): requests and responses, methods, status codes, headers and cookies. You make requests yourself in the last task.

**Check yourself:** solve `192.168.1.0/26`. How many usable hosts are there, and what is the broadcast address?

<details>
<summary>Answer</summary>

6 host bits, 64 addresses, 62 usable hosts, and the broadcast address is `192.168.1.63`.

</details>

[My Task 5 report](task-5-networking-tools-and-subnetting.pdf)

## Task 6: Set up a target machine

**Goal:** have your own weak machine that you are allowed to attack.

**Steps**

1. Download `metasploitable-linux-2.0.0.zip` from [SourceForge](https://sourceforge.net/projects/metasploitable/files/Metasploitable2/). Download it on your main computer, not inside Kali.
2. Extract it and find `Metasploitable.vmdk`.
3. In VirtualBox click **New** and use these settings:
   - Name: `Metasploitable2`
   - System: Linux, Ubuntu (64-bit), with no ISO image
   - Memory: 512 MB, 1 CPU, EFI off
   - Hard disk: use an existing file, and choose `Metasploitable.vmdk`
4. Open **File > Tools > Network Manager > Host-only Networks**. Create a network if there is none, and make sure **DHCP Server** is enabled. Mine was off, and the machines need it to get their addresses.
5. Turn Kali off. In its **Settings > Network**, leave Adapter 1 alone and set **Adapter 2** to **Host-only Adapter**.
6. For Metasploitable2, set **Adapter 1** to the same **Host-only Adapter**. Never use Bridged, because that puts it on your real network.
7. Start both machines. Log in to Metasploitable with `msfadmin` and `msfadmin`. There are no login boxes, so just type.
8. Find the target's address in Metasploitable:

   ```bash
   ifconfig
   ```

9. Ping it from Kali, using your own target's address:

   ```bash
   ping -c 4 192.168.56.4
   ```

   0% packet loss means your lab works.

10. You can also open DVWA in Kali, a weak website for practice:

    ```bash
    sudo apt install dvwa -y
    sudo dvwa-start
    ```

    Then open `http://127.0.0.1:42001` and log in with `admin` and `password`.

**Room:** [DVWA](https://tryhackme.com/room/dvwa). Start the machine and the AttackBox, then open the machine's IP address in the AttackBox browser. Your normal browser cannot reach it.

[My Task 6 report](task-6-vulnerable-lab-setup.pdf)
