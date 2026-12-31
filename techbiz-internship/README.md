# Ethical Hacking: learn it task by task

I am doing the Ethical Hacking internship at TechBiz Academy. Not everyone gets a place, so I am sharing what I did in each task. You can follow the same steps and build the same skills on your own.

This is my personal guide. It is not an official TechBiz Academy page.

## Who this is for

Beginners. You do not need any hacking experience.

## What you need

- A computer with about 8 GB of RAM and some free disk space
- A free [TryHackMe](https://tryhackme.com) account
- Internet for the downloads (Kali and Metasploitable 2 are large files)

## How to use this guide

1. Go in order, because each task uses the one before it.
2. Open the steps for the week and do them yourself.
3. Do the TryHackMe rooms for that task.
4. If you get stuck, open my report and compare your result with mine.
5. Write your own short report. Explaining it in your own words is how you find out if you understood it.

## The tasks

| Task | What you will learn | Steps | My report |
|---|---|---|---|
| 1 | CIA triad, types of hackers, the 5 phases of ethical hacking | [Steps](week-1/README.md#task-1-introduction-to-ethical-hacking) | [PDF](week-1/task-1-intro-to-ethical-hacking.pdf) |
| 2 | IP and MAC addresses, OSI model, ports, TCP vs UDP | [Steps](week-1/README.md#task-2-networking-basics) | [PDF](week-1/task-2-networking-basics.pdf) |
| 3 | Installing VirtualBox and Kali Linux | [Steps](week-1/README.md#task-3-build-your-lab) | [PDF](week-1/task-3-virtualbox-and-kali-setup.pdf) |
| 4 | Linux commands, files and permissions | [Steps](week-2/README.md#task-4-linux-fundamentals) | [PDF](week-2/task-4-linux-fundamentals.pdf) |
| 5 | ping, traceroute, DNS tools, netstat, subnetting | [Steps](week-2/README.md#task-5-networking-tools-and-subnetting) | [PDF](week-2/task-5-networking-tools-and-subnetting.pdf) |
| 6 | Setting up a target machine to practise on | [Steps](week-2/README.md#task-6-set-up-a-target-machine) | [PDF](week-2/task-6-vulnerable-lab-setup.pdf) |
| 7 | Finding public information about a target: whois, Google dorks, theHarvester, DNS records, OSINT | [Steps](week-3/README.md#task-7-footprinting-and-osint) | [PDF](week-3/task-7-footprinting-and-osint.pdf) |

I will add more tasks as I finish them.

## All the TryHackMe rooms

These were free when I did them. If a room asks you to pay, skip it.

| Task | Room |
|---|---|
| 1 | [Offensive Security Intro](https://tryhackme.com/room/offensivesecurityintroc101) |
| 1 | [Pentesting Fundamentals](https://tryhackme.com/room/pentestingfundamentals) |
| 1 | [Careers in Cyber](https://tryhackme.com/room/careersincyber) |
| 2 | [What is Networking?](https://tryhackme.com/room/whatisnetworking) |
| 2 | [Introductory Networking](https://tryhackme.com/room/introtonetworking) |
| 2 | [Networking Concepts](https://tryhackme.com/room/networkingconcepts) |
| 3 and 4 | [Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1) |
| 5 | [DNS in Detail](https://tryhackme.com/room/dnsindetail) |
| 5 | [HTTP in Detail](https://tryhackme.com/room/httpindetail) |
| 6 | [DVWA](https://tryhackme.com/room/dvwa) |
| 7 | [Passive Reconnaissance](https://tryhackme.com/room/passiverecon) |
| 7 | [Google Dorking](https://tryhackme.com/room/googledorking) |
| 7 | [OhSINT](https://tryhackme.com/room/ohsint) |
| 7 | [Shodan.io](https://tryhackme.com/room/shodan) |

The steps explain how to work through the rooms. My reports show my own results, including some answers, so try each room yourself before you open the report.

## The lab you will build

```
Your computer
└── VirtualBox
    └── Private network 192.168.56.0/24
        ├── Kali Linux        192.168.56.3   attacker
        └── Metasploitable 2  192.168.56.4   target
```

Your IP addresses may be different.

## Rules

- **Only test machines that you own or have permission to test.** Attacking anything else is illegal, even if you are only learning.
- **Keep the target machine on a private network.** It is weak on purpose.
- **If you are an intern at the academy, do not copy my reports.** Copied reports score zero. Do the work and write it yourself.
