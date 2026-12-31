# Week 3: finding information about a target

[Back to the main guide](../README.md)

## Task 7: Footprinting and OSINT

**Goal:** collect public information about a domain without touching the target directly. This is called passive reconnaissance.

I used `tryhackme.com`. Only read what is public. Do not scan, log in to or test anything you find.

**Steps**

1. Check that Kali has internet. If you set Adapter 1 to Host-only for your lab, change it back to NAT.
2. Look up who registered the domain, and save the result:

   ```bash
   mkdir -p ~/task7
   cd ~/task7
   whois tryhackme.com | tee whois.txt
   grep -Ei "registrar:|creation date|expir|name server|registrant" whois.txt
   ```

   The owner is often hidden. The address you see may belong to a privacy service and not to the company.

3. Try three Google dorks:

   ```
   site:tryhackme.com
   site:tryhackme.com filetype:pdf
   site:tryhackme.com inurl:room
   ```

   Look at the full address of each result. You may find a subdomain.

4. Collect subdomains and emails from public sources:

   ```bash
   theHarvester -d tryhackme.com -l 100 -b crtsh,hackertarget,rapiddns | tee harvester.txt
   ```

5. The same subdomain can appear many times, so remove the repeats and count again:

   ```bash
   grep -oE "^[a-zA-Z0-9._-]+\.tryhackme\.com" harvester.txt | sort -u | tee subdomains.txt
   wc -l subdomains.txt
   ```

6. Check the DNS records:

   ```bash
   nslookup -type=A tryhackme.com
   dig tryhackme.com MX
   dig tryhackme.com TXT
   ```

   MX shows who handles the email. TXT can show which outside services the domain uses.

7. Put everything in one recon notes file: owner, dates, DNS, email, subdomains and anything interesting.

**Rooms**

- [Passive Reconnaissance](https://tryhackme.com/room/passiverecon): whois, nslookup, dig, DNSDumpster and Shodan. Your own results from the steps above will help you.
- [Google Dorking](https://tryhackme.com/room/googledorking): how search engines work and how to use search operators.
- [OhSINT](https://tryhackme.com/room/ohsint): you get one picture. Save the original file, because a screenshot does not keep the hidden details. Run `exiftool` on it, then search for the name you find. For the Wi-Fi question, use the Network Search page on [WiGLE](https://wigle.net), not the map. You need a free account with a verified email.
- [Shodan.io](https://tryhackme.com/room/shodan): a search engine for devices on the internet. Some steps mention a paid Shodan account. You do not need to pay to read the room.

**Check yourself:** why is asking a public DNS server passive, but pinging the target active?

[My Task 7 report](task-7-footprinting-and-osint.pdf)
