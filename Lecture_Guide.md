# Cybersecurity Training
## Beginner Lecture and Practical Guide

**Six weeks | 3 days per week | 18 training days | 4 hours per day (9:00 AM – 1:00 PM) | 72 contact hours**
**40 guided practicals | 6 end-of-week practical labs | 6 weekly quizzes (5 questions each) | 6 weekly assignments**

This guide follows the uploaded curriculum and is designed for learners who are new to cybersecurity. Each week is a self-contained teaching unit delivered over three training days (for example Monday, Wednesday and Friday). Teach from the full lecture notes, discuss the everyday example and live scenario, then complete the daily practicals in order. The third day of every week ends with a **weekly practical lab**, a **5-question quiz** and the **weekly assignment briefing**.

## Course at a glance

| Week | Phase | Training days | Topics | End-of-week practical | Quiz | Assignment |
|---|---|---|---|---|---|---|
| 1 | Foundations | 1–3 | Risk and CIA, computers, networks, Linux | Lab 1 — My device profile in Linux | Quiz 1 | Assignment 1 — My cyber safety snapshot |
| 2 | People and Device Protection | 4–6 | Phishing and reporting, identity and access, endpoint security | Lab 2 — New staff member security setup | Quiz 2 | Assignment 2 — Account and phishing safety pack |
| 3 | Network Defense | 7–9 | Firewalls, Wi-Fi and VPNs, packet analysis, authorized testing | Lab 3 — Small office network review | Quiz 3 | Assignment 3 — Safer network design |
| 4 | Application and Data Security | 10–12 | Vulnerability management, web security, cryptography | Lab 4 — Verify a download and report a finding | Quiz 4 | Assignment 4 — Vulnerability and data protection report |
| 5 | Detection and Response | 13–15 | Cloud and email, logs and SOC, incident response | Lab 5 — From alert to incident record | Quiz 5 | Assignment 5 — Incident handling pack |
| 6 | Evidence, Governance and Career | 16–18 | Forensics, governance and privacy, careers, capstone | Lab 6 — Integrated capstone investigation | Quiz 6 | Assignment 6 — Final cybersecurity portfolio |

## Daily timetable (9:00 AM – 1:00 PM)

### Standard teaching day (Day 1 and Day 2 of each week)

| Time | Duration | Activity |
|---|---|---|
| 9:00 – 9:20 | 20 min | Review of previous session, simple explanation and learning goal |
| 9:20 – 10:20 | 60 min | Teach the main idea with examples, the live scenario and questions |
| 10:20 – 10:40 | 20 min | Trainer demonstrates on a screen |
| 10:40 – 10:55 | 15 min | Break |
| 10:55 – 12:35 | 100 min | Learners complete the day's practicals (about 50 minutes each; about 25 minutes each on four-practical days) |
| 12:35 – 1:00 | 25 min | Review results, ask questions and check understanding |

### End-of-week day (Day 3 of each week, Weeks 1–5)

| Time | Duration | Activity |
|---|---|---|
| 9:00 – 9:10 | 10 min | Review of the week so far and learning goal |
| 9:10 – 9:55 | 45 min | Teach the main idea with examples and questions |
| 9:55 – 10:10 | 15 min | Trainer demonstrates on a screen |
| 10:10 – 11:20 | 70 min | Learners complete the day's two practicals (about 35 minutes each) |
| 11:20 – 11:35 | 15 min | Break |
| 11:35 – 12:20 | 45 min | **Weekly practical lab** (combines the week's skills) |
| 12:20 – 12:40 | 20 min | **Weekly quiz** — 5 questions, individual, closed notes |
| 12:40 – 1:00 | 20 min | Go over quiz answers and give the **weekly assignment** briefing |

### Capstone day (Day 18)

| Time | Duration | Activity |
|---|---|---|
| 9:00 – 9:15 | 15 min | Capstone briefing, team roles and case pack handout |
| 9:15 – 10:45 | 90 min | Team investigation (Practical 39 / Lab 6) |
| 10:45 – 11:00 | 15 min | Break |
| 11:00 – 12:15 | 75 min | Team presentations and review (Practical 40) |
| 12:15 – 12:35 | 20 min | **Week 6 quiz** |
| 12:35 – 1:00 | 25 min | Quiz answers, final assignment briefing, individual reflection and course close |

Give learners time to follow each step. Demonstrate first, let them repeat it, and invite them to explain what they observed. They do not need prior coding or cybersecurity experience.

### Safety rules for every practical

- Work only on your own device, a device you have clear permission to use, or an instructor-provided lab.
- Never test a school, business, public website, Wi-Fi network or another person's account without written permission and a defined scope.
- Do not open suspicious links or attachments. Use the screenshots or sample messages supplied by the instructor.
- Use made-up names and sample data. Do not put real passwords, private messages or personal information in class worksheets.
- Do not disable antivirus, firewall, updates or other protective controls. If a task requires an administrator, ask the trainer.
- Stop and tell the trainer if a screen or result differs from the instructions.

These rules also apply to every lab, quiz discussion and take-home assignment.

### Simple words to remember

| Word | Beginner meaning |
|---|---|
| Asset | Something valuable to protect, such as a laptop or student record |
| Threat | Something that could cause harm |
| Vulnerability | A weakness that could be used to cause harm |
| Risk | How likely harm is and how serious it would be |
| Control | A step that lowers risk |
| Evidence | Information that helps show what happened |
| Scope | The exact devices, accounts and activities approved for a test |

---

# Week 1 — Foundations
## Days 1–3: Understand systems before securing them

**Phase:** Foundations  
**Duration:** 3 training days / 12 contact hours (9:00 AM – 1:00 PM)  
**Audience:** Complete beginners  
**Approach:** Practical-first • Instructor demonstration • Guided practice

> **Week 1 theme:** Understand the system before you learn how to secure it.

## Week 1 learner outcomes

By the end of Week 1, learners should be able to:
1. Explain assets, threats, vulnerabilities, risks and controls using everyday examples.
2. Describe confidentiality, integrity and availability (CIA).
3. Find basic operating-system, account, file and network information on their own computer.
4. Use beginner Linux commands to navigate and search a practice file.

### Three-day plan

| Day | Lesson | Practicals | End-of-day extras |
|---|---|---|---|
| 1 | Cybersecurity, risk, CIA and ethics | 1–2 | — |
| 2 | Computers, accounts, files and networking | 3–6 | — |
| 3 | Linux basics | 7–8 | Lab 1 • Quiz 1 • Assignment 1 |

## Day 1 — Cybersecurity foundations, risk and ethics

### Lecture notes

#### Welcome: why cybersecurity matters to you

Good morning, and welcome to the first day of the course. Before we talk about hackers, tools or networks, think about how much of your life already runs through a screen. You chat with family on WhatsApp, send money with a mobile banking app or a POS agent, check results on a school portal and store photos that you would not want strangers to see. Each of these things has value, and anything with value can be lost, stolen, changed or blocked. Cybersecurity is the practice of protecting devices, accounts, networks and information so that the people who depend on them can keep using them safely. It is not only a job for experts in big companies. Every person who owns a phone is already making security decisions every day, whether they realise it or not.

In this course you will learn to think like a defender. A defender asks three calm questions: what am I protecting, what could go wrong, and what sensible step reduces the chance or the damage? If you can answer those three questions clearly, you are already doing the core work of cybersecurity.

#### The five words we will use all course

Let us start with a house. The house and everything inside it is an **asset**, something valuable that we want to protect. A burglar is a **threat**, something or someone that could cause harm. A window that does not lock properly is a **vulnerability**, a weakness the threat could use. The chance that the burglar comes through that window, combined with how bad it would be if they did, is the **risk**. A good lock, a security light or a dog are **controls**, steps that lower the risk.

Now move the same idea to the digital world. Your email account is an asset. A scammer who wants to read your messages is a threat. A short password that you also use on five other websites is a vulnerability. The risk is that someone takes over your account and uses it to trick your friends. Turning on multi-factor authentication (MFA) and using a unique passphrase are controls. Notice that a control does not have to make risk disappear completely. A lock does not make a house impossible to enter; it makes entering harder and slower. Security is about reducing risk to a level we can live with, not about perfection.

It is worth practising the difference between a threat and a vulnerability, because beginners often mix them up. A threat is outside your control: you cannot stop criminals from existing. A vulnerability is usually something you can fix: you can change a weak password, install an update or lock a screen. That is why defenders spend so much time finding and fixing vulnerabilities.

#### The CIA triad

Security professionals use a simple model called the **CIA triad** to describe what “protected” means. It has nothing to do with spy agencies. The three letters stand for confidentiality, integrity and availability.

**Confidentiality** means only the right people can see the information. Your exam results should be visible to you, your parents and your teachers, not to the whole class. If a stranger reads your private messages, confidentiality has been broken.

**Integrity** means information stays correct and is not changed without permission. If someone secretly changes a mark on a result sheet from 45 to 85, or edits the account number on a payment request, integrity has been broken. Integrity problems can be more dangerous than leaks because people continue to trust information that is no longer true.

**Availability** means people can use the information or service when they need it. If the school portal is down on registration day, or your phone is lost and you cannot reach your notes, availability has been broken. Backups, spare equipment and reliable power all support availability.

When you hear about any security incident, try to name which of the three was affected. Often more than one is. A stolen laptop affects confidentiality (someone may read the files) and availability (the owner no longer has them). Ransomware, which locks files and demands payment, mainly attacks availability, and sometimes confidentiality too if the criminals also copy the files.

#### Ethics: the line you must never cross

The skills in this course are powerful. The same knowledge that helps you protect a network could be misused to harm one. What separates a security professional from a criminal is not skill but **permission**. A defender only examines systems they own or have clear, written permission to test. Trying to log into someone else's account, scanning a school or company network without approval, or reading other people's messages is wrong and, in Nigeria and most other countries, is a crime under cybercrime laws, even if you “only wanted to see if it works.”

Throughout this course, every practical uses your own device, sample data or a lab the trainer has prepared. If you are ever unsure whether something is allowed, the answer is to stop and ask. Asking is a professional skill, not a sign of weakness.

#### Summary

Today you learned that cybersecurity is about protecting things of value, that we describe problems using assets, threats, vulnerabilities, risks and controls, and that the CIA triad helps us explain what kind of harm is possible. Most importantly, you learned that ethical security work always starts with permission. In the practicals you will apply these ideas to your own life by building a personal asset-and-risk map and looking at a simple file through the CIA lens.

### Everyday example

A learner's phone is lost on a bus. If the screen has no lock, private photos may be seen (confidentiality). If someone changes a saved assignment, it may no longer be trustworthy (integrity). If the learner cannot sign in to class, the information is unavailable (availability). A screen lock, backups and account recovery options each help in a different way.

### Practical 1 — Make a personal asset-and-risk map

**You need:** paper or a notes app. **Use:** only made-up examples; do not write passwords.

1. List five things you use or care about, such as a phone, school email, photos, mobile money account or assignment.
2. For each one, write one thing that could go wrong, such as loss, a guessed password or a scam message.
3. Write what the harm could be: private information exposed, money lost, or work unavailable.
4. Add one protection, such as a screen lock, MFA, backup or asking an adult to verify a payment request.
5. Circle the protection that would help the most and explain why.

**Example:** School email → fake sign-in message → someone reads school messages → use MFA and report unexpected sign-in prompts.

**Check:** The learner can tell the difference between an asset, a threat and a control.

### Practical 2 — Apply the CIA triad to a file

**You need:** a new practice document on your own device.

1. Open Notepad, Text Editor or another basic writing app.
2. Type a made-up class note, such as “Science revision: plants need light and water.” Do not include personal details.
3. Save it in a folder named `Cybersecurity Practice`.
4. Discuss: who should be able to read it (confidentiality)? How would you notice an unwanted edit (integrity)? How could you get it back if deleted (availability)?
5. Choose one protection for each answer: restricted access, a review/copy, and a backup.

**Check:** Learner gives one everyday example for each CIA word.

## Day 2 — Computers, operating systems, files and networking

### Lecture notes

#### How a computer is organised

To protect a computer, you first need a simple picture of how it works. Every computer, whether it is a laptop, a desktop, a phone or a server in a data center, has **hardware**: the physical parts such as the processor, memory, storage drive, screen and network card. On top of the hardware runs the **operating system**, such as Windows, Linux, macOS or Android. The operating system is the manager of the machine. It decides which programs can run, which user is signed in, where files are stored and how the computer talks to the network.

The programs you open yourself, such as a browser or a word processor, are **applications**. When any program is running, the operating system tracks it as a **process**. Some processes are applications you can see; many others run quietly in the background, handling updates, printing, antivirus scanning or network connections. Security analysts often look at running processes because harmful software also runs as a process, sometimes with a name chosen to look harmless. You will open Task Manager or System Monitor today, but you will only look; ending a process you do not understand can crash the computer.

#### Files, extensions and why names can lie

Everything stored on a computer is kept in **files**, organised in **folders**. A file's **extension**, the letters after the final dot in its name, tells the operating system what kind of file it is: `.docx` for a Word document, `.pdf` for a PDF, `.jpg` for a picture and `.exe` for a Windows program. Attackers take advantage of this. A file named `Exam_Timetable.pdf.exe` may appear as `Exam_Timetable.pdf` if the computer hides extensions, but it is actually a program. Opening it runs whatever the attacker wrote. This is one reason we never open unexpected attachments, and why it is helpful to know where to see a file's real type, size and modified date.

#### User accounts and administrator rights

Computers separate people using **user accounts**. A **standard account** can run programs and save personal files but cannot change important system settings. An **administrator account** can install software, change security settings and access other users' files. If you browse the internet and open email while signed in as an administrator, any harmful program you accidentally run gets administrator power too. That is why good practice is to use a standard account for daily work and only use administrator rights when needed. This idea, giving only the access that is required, will return in Week 2 as the principle of least privilege.

#### Updates

Software is written by people, and people make mistakes. When a company discovers a security mistake in its software, it releases an **update**, sometimes called a patch, to fix it. Criminals study these updates too and quickly target devices that have not installed them. Keeping a device updated is one of the simplest and most effective controls you can apply. On shared or school computers, updates are usually managed by IT staff, so you check status but ask before installing.

#### What a network is

A **network** is two or more devices connected so they can share information. Your home Wi-Fi is a small network; the internet is a gigantic network of networks. For devices to send information to each other, each one needs an **address**, just as letters need a house address. On a network this is the **IP address**. At home or in class, your laptop usually has a **private** IP address such as `192.168.1.15`, which only has meaning inside that local network. The **router** connects the local network to the internet and acts as the **default gateway**: whenever your computer wants to reach something outside the local network, it sends the traffic to the gateway first.

Humans prefer names like `example.com` to numbers. The **Domain Name System (DNS)** works like a phone contact list: you look up a name and it gives you the number (the IP address) to connect to. If DNS stops working, you might still have an internet connection but be unable to open websites by name, which is a common troubleshooting puzzle.

#### Simple troubleshooting, careful conclusions

Today you will use a few built-in tools. `ipconfig` on Windows and `ip addr` or `ip route` on Linux show your computer's addresses and gateway. `ping 127.0.0.1` sends a test message to your own computer to check that its network software works; `127.0.0.1` always means “this machine.” `nslookup` asks DNS for the address of a name.

An important lesson in security is not to jump to conclusions. If a test fails, it may be because the classroom network blocks that tool, the Wi-Fi dropped, or you typed something wrong. A failed ping is not proof of an attack. Defenders write down what they observed and test step by step before deciding what it means.

#### Summary

You now have a mental map: hardware runs an operating system, which runs applications and processes, stores files and manages accounts. Devices join networks using IP addresses, reach the internet through a gateway and find websites using DNS. In the practicals you will find this information on your own computer and draw your own network.

### Practical 3 — Find your computer's basic information

**You need:** your own computer. Do not change settings.

1. On Windows, open **Settings → System → About**. On Ubuntu/Linux, open **Settings → About** (or use `hostnamectl` in Terminal).
2. Note the operating system name and version and the device name. Do not share a serial number publicly.
3. Open the task manager: press `Ctrl+Shift+Esc` on Windows, or open **System Monitor** on Linux.
4. Find one running application and one background process. Do not end either process.
5. Explain the difference: an application is what you opened; a process is a program currently running.

**Check:** Learner can locate the OS version and describe one running process.

### Practical 4 — Review a file and account safely

1. In File Explorer or Files, open the practice folder from Practical 2.
2. Find the file name, file type/extension and last-modified date. Do not open unknown files.
3. On Windows, open **Settings → Accounts** and identify whether the signed-in account is standard or administrator if shown. On Linux, open **Settings → Users** and view your account type; do not change it.
4. Open **Settings → Windows Update** or **Software Updater** and check whether updates are offered. Do not interrupt an update already in progress; ask the trainer before installing on a shared device.
5. Record one safe observation and one question for the trainer.

**Check:** Learner can describe why administrator access should be limited and updates matter.

### Practical 5 — Trace your own network connection

1. Connect to your home or classroom network with permission.
2. On Windows, open Command Prompt and type `ipconfig`. On Linux, open Terminal and type `ip addr`.
3. Find the connected network interface and its local IP address. Do not post this information publicly.
4. On Windows, type `ipconfig` and find **Default Gateway**. On Linux, type `ip route` and find the line marked `default`.
5. Draw: `This computer → Wi-Fi router → Internet`. Label the computer's address and router as the gateway.

**Check:** Learner can explain that a local IP address helps identify a device on its network.

### Practical 6 — Check connectivity and name lookup

1. Open Command Prompt or Terminal.
2. Type `ping 127.0.0.1`. This tests the computer's own network software, not another person's device.
3. Type `nslookup example.com` (Windows/Linux) or `dig example.com` if `dig` is installed.
4. Note whether the name lookup returned an address. A blocked response does not automatically mean something is broken; school networks may restrict tools.
5. Close the window and write what each check tested: local network software versus looking up a website name.

**Check:** Learner can explain that DNS looks up names and that one failed test is not proof of an attack.

## Day 3 — Linux command line

### Lecture notes

#### Why defenders learn Linux

Linux is an operating system, like Windows, but it is free, open source and extremely common behind the scenes. Most web servers, cloud systems, network devices and many security tools run on Linux. Android phones are built on Linux too. A cybersecurity professional who can move confidently around a Linux system can read logs, check files and use defensive tools that may not have a graphical interface at all. You do not need to become a programmer; you need to be comfortable asking the computer simple questions by typing.

#### The terminal and the shell

On Linux you type commands into a **terminal**, a window that runs a program called a **shell**. The shell reads what you type, runs the matching command and prints the result. At first this feels slower than clicking, but it becomes faster and more precise with practice, and it allows tasks to be repeated and recorded exactly. When you open a terminal you will see a **prompt**, often showing your username, the computer name and your current location, followed by a `$`. That prompt is the shell waiting for your instruction.

#### The file system as a tree

Linux arranges all files in one tree that starts at the **root**, written as `/`. Under it are folders such as `/home` for users' personal files, `/etc` for system configuration and `/var/log` for log files. Each user has a **home folder**, for example `/home/aisha`, shortened as `~`. When you open a terminal, you usually start in your home folder.

Four commands let you find your way. `whoami` tells you which user account you are using, which matters because permissions depend on the user. `pwd`, “print working directory,” tells you where you are in the tree. `ls` lists what is in the current folder, and `ls -l` shows extra details. `cd` changes directory: `cd Documents` moves into the Documents folder, and `cd` on its own takes you home. If you ever feel lost, `pwd` and `cd` will always rescue you.

#### Creating, reading and searching files

`mkdir` makes a new folder. `cat` displays the contents of a text file. `grep` searches inside text for a word or pattern, and it is one of the most useful commands for security work: analysts use it to search thousands of log lines for a username, an error or an IP address in seconds.

You will also meet **redirection**. The `>` symbol sends a command's output into a file, replacing anything already there. The `>>` symbol adds the output to the end of a file without deleting what is already in it. Mixing these up is a classic beginner mistake that can erase notes, so read your command before pressing Enter.

#### Permissions: who can do what

Run `ls -l` on a file and you will see something like `-rw-r--r--`. These letters are **permissions**. They are grouped in threes for the file's owner, the owner's group and everyone else. `r` means read, `w` means write (change) and `x` means execute (run as a program). So `-rw-r--r--` means the owner can read and change the file, while everyone else can only read it. Permissions are a direct example of confidentiality and integrity controls built into the operating system. Today we only observe permissions; we do not change them.

#### A word about sudo

You may see online instructions that start with `sudo`. This command runs whatever follows with administrator (root) power. Used carelessly, it can delete system files or weaken security. In this course we do not use `sudo`. A good habit for life: never run a command you do not understand, especially one copied from the internet that begins with `sudo`.

#### Pulling the week together

This week you have learned the language of risk, the CIA triad, the parts of a computer, the basics of networking and now the Linux command line. In today's lab you will use Linux commands to build a small profile of your own device, find your gateway in that profile and connect each part of the CIA triad to a real control. Then you will take your first quiz and receive your first assignment. Take your time; accuracy and care matter more than speed.

### Practical 7 — Navigate Linux without changing the system

**You need:** a Linux computer or instructor-provided Linux virtual machine. Do not use `sudo`.

1. Open **Terminal** from the applications menu.
2. Type `whoami` and press Enter to see the current username.
3. Type `pwd` to see the current folder.
4. Type `ls` to list items in that folder, then `cd Documents` if that folder exists, followed by `pwd` again.
5. Type `cd` to return to your home folder. Write down what each command showed.

**Check:** Learner uses `whoami`, `pwd`, `ls` and `cd` correctly.

### Practical 8 — Create and search a practice note in Linux

1. In Terminal, type `mkdir -p ~/Cybersecurity-Practice`.
2. Type `printf 'class practice: report suspicious messages\n' > ~/Cybersecurity-Practice/notes.txt`.
3. Type `cat ~/Cybersecurity-Practice/notes.txt` to display the note.
4. Type `grep 'suspicious' ~/Cybersecurity-Practice/notes.txt` to find the word.
5. Type `ls -l ~/Cybersecurity-Practice/notes.txt` and observe the file permissions. Do not change them.

**Check:** Learner can explain that `>` writes the practice note and `grep` searches its text.

## Week 1 Practical Lab — My device profile in Linux (11:35 – 12:20)

**Goal:** combine the week's skills (CIA, computer information, networking and Linux) into one short device profile.
**You need:** a Linux computer or instructor-provided Linux virtual machine. Do not use `sudo`. Keep the file on your own device; do not upload or share it.

1. Create a lab folder and move into it: `mkdir -p ~/Week1-Lab` then `cd ~/Week1-Lab`.
2. Save your username into a profile file: `whoami > profile.txt`.
3. Add system information: `hostnamectl >> profile.txt`. If `hostnamectl` is not available, use `uname -a >> profile.txt`. (`>>` adds to the end of the file instead of replacing it.)
4. Add network route information: `ip route >> profile.txt`.
5. Display the file with `cat profile.txt`, then find the gateway line with `grep default profile.txt`.
6. View the file's permissions with `ls -l profile.txt` and write who can read it.
7. On paper, draw `This computer → router (gateway) → Internet` and write one confidentiality, one integrity and one availability risk for this device, each with one control.

**Check:** Learner can explain what each command added to the file, point to the gateway and link each CIA risk to a sensible control.

## Week 1 Quiz (12:20 – 12:40)

Choose the best answer for each question.

1. Which part of the CIA triad means *only the right people can see the information*?
   A. Availability  B. Confidentiality  C. Integrity  D. Authorization
2. A weak email password is best described as a:
   A. Threat  B. Control  C. Vulnerability  D. Asset
3. What does DNS do?
   A. Encrypts all internet traffic  B. Finds the IP address associated with a website name  C. Removes viruses  D. Creates user accounts
4. Which Linux command shows the folder you are currently in?
   A. `whoami`  B. `ls`  C. `pwd`  D. `cat`
5. What does `ping 127.0.0.1` test?
   A. The school's web server  B. Your own computer's network software  C. Another learner's laptop  D. The router administrator page

## Week 1 Assignment — My cyber safety snapshot

**Due:** start of Day 4 (Week 2). **Format:** handwritten or a document saved on your own device. Use made-up or anonymized details only.

1. **Asset-and-risk table:** list five household or school assets (made-up is fine). For each, write one threat, one vulnerability, the possible harm and one control.
2. **Network drawing:** draw your home or classroom network (device → router → internet). Do not include real IP addresses, Wi-Fi names or passwords; use labels such as “Laptop” and “Router”.
3. **Linux cheat sheet:** write the eight commands used this week (`whoami`, `pwd`, `ls`, `cd`, `mkdir`, `cat`, `grep`, `ls -l`) with one sentence each explaining what it does.
4. **Reflection (100–150 words):** which CIA principle do you think matters most for a school and why?

**Marking (10 points):** asset table 3 • network drawing 2 • cheat sheet 3 • reflection 2.

---

# Week 2 — People and Device Protection
## Days 4–6: Recognize scams, protect accounts and check devices

**Phase:** Protection and Defense (part 1)  
**Duration:** 3 training days / 12 contact hours (9:00 AM – 1:00 PM)  
**Audience:** Beginners who completed Week 1  
**Approach:** Sample-based awareness • Safe configuration review • Guided lab

> **Week 2 theme:** People and devices are the first line of defense — pause, verify, and protect accounts.

## Week 2 learner outcomes

By the end of Week 2, learners should be able to:
1. Recognize common phishing signs and write a clear, safe report.
2. Explain identification, authentication and authorization.
3. Apply unique passphrases, MFA and least-privilege thinking.
4. Locate endpoint, update and firewall protection settings without disabling them.

### Three-day plan

| Day | Lesson | Practicals | End-of-day extras |
|---|---|---|---|
| 4 | Threat awareness and safe reporting | 9–10 | Collect Assignment 1 |
| 5 | Passwords, MFA and access control | 11–12 | — |
| 6 | Windows endpoint security | 13–14 | Lab 2 • Quiz 2 • Assignment 2 |

## Day 4 — Cyber threats and safe reporting

### Lecture notes

#### Why attackers target people

Organisations spend money on firewalls and antivirus, but criminals know that the easiest way past technology is often a person who is busy, kind, scared or curious. Tricking people into giving away information or taking a harmful action is called **social engineering**. It works because it uses normal human behaviour against us. Most successful attacks against individuals and small organisations start with a message, not with clever code.

#### The many faces of phishing

**Phishing** is a message designed to make you reveal information, open a harmful file, click a dangerous link or send money. It arrives by email, but it has many cousins. **Smishing** uses SMS text messages, such as a fake bank alert saying your account has been blocked. **Vishing** uses voice calls, for example someone pretending to be from your bank asking you to read out a one-time code. On WhatsApp and social media, criminals take over one person's account and message their contacts asking for urgent help or money. Fake job offers, fake scholarship forms, fake “you have won” promotions and fake delivery notices are all common.

The details change, but the pattern stays the same: the message pushes you to act quickly without thinking.

#### The emotional levers

Attackers press on a small set of emotions. **Urgency** says you must act now or lose something. **Authority** pretends to come from a boss, head teacher, bank or government office, people we feel we must obey. **Fear** threatens account closure, legal trouble or embarrassment. **Greed or hope** offers money, prizes or jobs. **Curiosity** dangles a document called “Salary list” or “Exam leak.” **Secrecy** tells you not to discuss it with anyone, which is a huge warning sign because it stops you from checking.

When you notice a strong emotion while reading a message, treat that feeling as an alarm. Pause before doing anything.

#### SULAR-V: a simple checklist

To inspect a message calmly, use **SULAR-V**. Look at the **Sender**: is the address what you expect, or is it a lookalike such as a free email account claiming to be a bank? Remember that the display name can be anything; anyone can call themselves “Head Teacher.” Look for **Urgency** and pressure. Look at any **Link**: the text you see can differ from where it really goes, and criminals use names like `schoo1-portal.com` with the number one instead of the letter L. Consider any **Attachment**, especially unexpected ones or files that are programs in disguise. Check the **Request**: does it ask for a password, a code, a payment or a change of bank details? Legitimate organisations do not ask for your password or one-time code. Finally, **Verify** using a separate, trusted method: call the person on a number you already have, visit the official website by typing the address yourself, or ask in person. Never verify using the phone number or link inside the suspicious message, because the criminal controls those.

#### Reporting without fear

Many people who click a bad link feel embarrassed and say nothing. That silence helps the attacker. Organisations need a reporting culture where people are thanked, not blamed, for reporting quickly. A good report is short and factual: when the message arrived, through which channel, what it asked for, what clues made it suspicious and what you did. It should never include your password or codes. If you did click or enter information, report that too, immediately, so the IT team can secure the account. Speed matters more than pride.

#### Summary

Social engineering targets human feelings. Phishing appears by email, SMS, calls and chat apps, and it usually uses urgency, authority, fear, greed, curiosity or secrecy. SULAR-V gives you a calm way to inspect a message, and the golden rule is to verify through a separate trusted channel and then report. In the practicals you will analyse a fake message and write a professional report.

### Live scenario — “The urgent school payment”

A staff member receives a message that appears to come from the head teacher: “I am in a meeting. Pay this supplier now and keep it confidential.” Ask the class to identify the asset, threat, warning signs, possible impact and safe control. The safe response is not to use the contact details in the message: pause and verify with the head teacher using a known phone number or in person, then report the message using the organization's normal channel.

### Practical 9 — Spot warning signs in a sample message

**You need:** an instructor-provided screenshot or printed fake message. Do not search for or open a real suspicious message.

1. Read the message without clicking anything.
2. Check the sender name and address, unexpected urgency, spelling, link text, attachment and requested action.
3. Use **SULAR-V**: Sender, Urgency, Link, Attachment, Request, Verify.
4. Mark each clue as “present,” “not present” or “not enough information.”
5. Write the safe next step: use a separate trusted contact method to verify, then report it.

**Check:** Learner explains why a familiar display name is not proof of identity.

### Practical 10 — Write a safe reporting message

1. Open a blank practice document.
2. Write the date/time of the simulated message, the channel where it arrived and what it asked the recipient to do.
3. Describe suspicious clues without copying or opening the link or file.
4. Add the action taken: “I did not click. I verified using a known contact method. I reported it to [teacher/IT contact].”
5. Read the report aloud to a partner and check that it is factual, calm and does not include a password.

**Check:** The report is factual, calm and contains no secrets.

## Day 5 — Identity, passwords and access control

### Lecture notes

#### Who are you, and what are you allowed to do?

Think about the gate of a secondary school. The gateman asks your name: that is **identification**. You show your school ID card: that is **authentication**, proving you are who you claim to be. Once inside, you can enter your classroom but not the staff room or the exam office: that is **authorization**, deciding what you are allowed to do. Computer systems follow exactly the same three steps, and together they are called **identity and access management**, or IAM. Your username identifies you, your password or fingerprint authenticates you, and the system's permissions authorize what you can see and change.

#### How passwords get stolen

Passwords remain the most common form of authentication, and criminals have many ways to get them. They **guess** common passwords such as `123456`, `password` or a name followed by a year. They use passwords leaked from one website in a **data breach** and try them on other websites, which works whenever people **reuse** the same password. They **phish** passwords with fake login pages. They watch over people's shoulders or find passwords written on sticky notes.

The defence starts with length and uniqueness. A **passphrase**, several unrelated words strung together, is long, hard to guess and easier to remember than a short jumble of symbols. More important than complexity is that every important account has a **different** password, so a leak from one site does not unlock the others. Nobody can remember dozens of unique passphrases, which is why **password managers** exist: they store passwords securely behind one strong master passphrase and can generate new ones for you.

#### Multi-factor authentication

Even a strong password can be stolen. **Multi-factor authentication (MFA)** adds a second proof of a *different type*. The three factor types are something you **know** (a password or PIN), something you **have** (your phone or a security key) and something you **are** (a fingerprint or face). A password plus a code from an authenticator app on your registered phone is true MFA. A password plus a security question is not, because both are things you know. With MFA, a criminal who steals your password still cannot sign in without your phone.

Not all second factors are equally strong. Codes sent by SMS are better than nothing but can be intercepted or redirected through SIM swap fraud. Authenticator apps and security keys are stronger. Whatever you use, never share a one-time code with anyone; a caller asking for your code is always a scammer. Also set up **recovery options** you control, such as backup codes stored safely, so you can get back into your account if you lose your phone.

#### Least privilege and roles

**Least privilege** means giving each person only the access they need to do their job, and nothing more. A class teacher needs to enter marks for their own subject but does not need access to staff salaries. If that teacher's account is ever compromised, least privilege limits the damage. Organisations make this manageable with **role-based access control**: instead of setting permissions for every person individually, they define roles such as learner, teacher, bursar and IT administrator, give each role the right permissions and then assign people to roles.

#### The account lifecycle and shared accounts

Access needs care from start to finish. When someone joins, they should get their own account with the right role. When their job changes, their access should change too. When they leave, their account must be disabled promptly, and any shared passwords they knew must be changed. Many real incidents come from old accounts that nobody remembered to switch off.

**Shared accounts**, where several people use the same login, create another problem: accountability. If five people know the password to the office account and something bad happens, nobody can tell who did it. Individual accounts make it possible to see who did what, which protects honest staff as much as it catches mistakes.

#### Summary

IAM answers “who are you?” and “what may you do?” through identification, authentication and authorization. Unique passphrases, password managers and MFA protect sign-ins, while least privilege, roles and a clean account lifecycle limit damage. In the practicals you will strengthen one of your own accounts and design a role-and-access table.

### Everyday example

A classroom has a teacher, learners and visitors. If everyone uses the same key, it is hard to know who entered and visitors might reach staff rooms. Individual accounts, role-based permissions and a guest network work like separate keys for separate needs.

### Live scenario — “A shared account after a staff change”

A former employee still knows a shared office password. Ask what could go wrong and what the organization should do. Good answers include disabling the old account, changing shared secrets, reviewing access, enabling MFA and keeping an owner for each account. Do not ask learners to try the old password.

### Practical 11 — Improve one account's sign-in safety

**Use:** your own account or a trainer-provided practice account. Never tell the class your password or MFA code.

1. Open the account's official settings by typing its known address yourself or using its official app.
2. Find **Security**, **Sign-in** or **Two-step verification**.
3. If allowed, turn on MFA and follow the service's official setup prompts. If not, write down where the setting is and ask the account owner.
4. Save recovery information in a safe place that is not shared with the class. Do not use a classmate's phone or account as your recovery method.
5. Check for sign-in alerts and sign out of the practice session when finished.

**Check:** Learner can name two independent sign-in factors without revealing either one.

### Practical 12 — Make a role-and-access table

1. Create a table with three pretend roles: learner, teacher and IT administrator.
2. Add resources: class notes, grades, staff payroll and Wi-Fi settings.
3. For each role/resource pair, write “view,” “edit” or “no access.”
4. Give each person only the access needed for the job. For example, learners may view their own grades but not payroll.
5. Add a row for “person leaves the organization”: the account owner should disable access and review shared access.

**Check:** Learner can explain least privilege and why shared accounts make accountability difficult.

## Day 6 — Windows endpoint security

### Lecture notes

#### What an endpoint is

In security, an **endpoint** is any device that people use to connect to a network: laptops, desktops, phones, tablets, and even printers and smart TVs. Endpoints are where people read email, open files and browse the web, so they are where many attacks land. Protecting endpoints is a large part of everyday defensive work.

#### A short tour of malware

**Malware** is any software designed to cause harm. A **virus** attaches itself to other files and spreads when they are shared. A **worm** spreads by itself across networks without anyone opening a file. A **trojan** pretends to be something useful, such as a free game or a cracked copy of paid software, while doing something harmful in the background. **Spyware** secretly watches what you do, sometimes recording keystrokes to capture passwords. **Ransomware** encrypts files and demands payment to unlock them; it has shut down hospitals, schools and businesses around the world. You do not need to memorise every type, but you should know that malware usually arrives through a user action such as opening an attachment, installing an untrusted app or plugging in an unknown USB drive, or through an unpatched weakness.

#### Layers of endpoint protection

No single control stops everything, so defenders use **layers**. **Antivirus**, or the more advanced **endpoint detection and response (EDR)** tools used by organisations, scans files and behaviour for signs of malware. On Windows, Microsoft Defender is built in and should remain switched on. **Updates** close the weaknesses that malware and attackers use; many large outbreaks spread through vulnerabilities that already had a fix available months earlier. A **host firewall** controls which network connections the computer will accept, blocking unwanted incoming traffic. **Screen locks** stop a passer-by from using an unattended device, and **device encryption**, such as BitLocker on Windows, protects data if the device is stolen. Using a **standard account** for everyday work limits what malware can change.

Equally important are the habits of the user. Install software only from official sources and app stores. Avoid pirated software, which is a very common way malware is delivered. Be careful with USB drives from unknown sources. Restart when updates ask you to, rather than postponing for weeks.

#### Never disable protections

When a computer feels slow or a security warning gets in the way, it is tempting to turn the protection off. This is exactly what attackers hope for, and some malware even instructs victims to disable antivirus. In this course, and in professional life, you report a warning or a status that says “action needed” to the responsible person rather than switching controls off. Your job today is to find where these protections live and read their status, which is what a support or security analyst does during a routine check.

#### Bringing the week together

This week has followed a clear story. Attackers often start by tricking people, so we learned to recognise and report phishing. Stolen passwords are a major risk, so we learned about passphrases, MFA and least privilege. Finally, the device itself must be protected with updates, antivirus, a firewall and a screen lock. In today's lab you will combine all three into a day-one security checklist for a new staff member, and then you will complete the Week 2 quiz and receive your assignment.

### Practical 13 — Review Windows protection status

1. Open **Start → Windows Security**.
2. Select **Virus & threat protection** and note whether protection appears on or needs attention.
3. Select **Firewall & network protection** and view the active network profile.
4. Check **App & browser control** for any visible warning or status.
5. Do not switch off a control or change a warning setting. Record the result and show the trainer if something says “action needed.”

**Linux option:** open the installed security/update settings and review status with the trainer. Do not install or remove firewall software during this exercise.

**Check:** Learner can locate protections and report status without disabling them.

### Practical 14 — Check update and sign-in settings

1. On Windows, open **Settings → Windows Update**. On Linux, open **Software Updater** or the system's update page.
2. Note whether the system says it is up to date or offers updates.
3. Open **Settings → Accounts → Sign-in options** (Windows) or **Settings → Users** (Linux).
4. Confirm that the device uses a screen lock or password. Do not change another person's settings.
5. Write one reason updates and screen locks help. Ask the owner/trainer before installing updates on a shared classroom device.

**Check:** Learner can describe how updates fix known problems and screen locks limit casual access.

## Week 2 Practical Lab — New staff member security setup (11:35 – 12:20)

**Scenario:** “Zainab” (a fictional person) starts work as a receptionist at a small office. On her first morning she receives an email titled “IT Helpdesk — confirm your password today or lose access.”
**You need:** the trainer's printed copy of the fake email and your own device. Use made-up details only.

1. **Phishing check:** apply SULAR-V to the sample email and write a three-line safe report (what arrived, warning signs, action taken).
2. **Access:** add a “receptionist” row to your Practical 12 table. Decide view/edit/no access for front-desk calendar, visitor log, staff payroll and Wi-Fi settings.
3. **Sign-in plan:** write Zainab's sign-in rules in plain language — a long unique passphrase (do not write an example password), MFA with a registered phone and no shared accounts.
4. **Device check:** on your own device, record the status of virus protection, firewall profile, updates and screen lock (from Practicals 13–14). Record only; change nothing.
5. **Combine:** put steps 1–4 on one page titled **Day-One Security Checklist**.

**Check:** The checklist includes a safe phishing response, least-privilege access, real MFA (two different factor types) and device status without any secrets.

## Week 2 Quiz (12:20 – 12:40)

1. A message that appears to come from the head teacher urgently asks you to pay a supplier. What is the safest action?
   A. Reply to the message to confirm  B. Pay quickly to avoid trouble  C. Verify using a known phone number or in person, then report it  D. Forward it to classmates for advice
2. Which combination is true multi-factor authentication?
   A. Two different passwords  B. A password and a code from a registered phone  C. A PIN and a password  D. A password and a security question
3. What does *least privilege* mean?
   A. Everyone gets administrator access  B. People get only the access needed for their role  C. One shared account for the whole team  D. Accounts with no password
4. Windows Security on a classroom PC shows “action needed.” What should a learner do?
   A. Turn off antivirus to make the warning go away  B. Ignore it  C. Record the message and tell the trainer  D. Uninstall Windows Security
5. Which step authorizes a user (decides what they can do)?
   A. Typing a username  B. Entering a password  C. Checking the user's permissions for a resource  D. Restarting the computer

## Week 2 Assignment — Account and phishing safety pack

**Due:** start of Day 7 (Week 3). Use made-up names and examples only.

1. **Awareness one-pager:** design a one-page poster for a school notice board explaining SULAR-V with a fictional example message.
2. **Personal account plan:** for three types of account (email, social media, mobile money — fictional or generic), write which MFA option you would use and how you would store recovery codes. Do not write any password.
3. **Access table:** create a role-and-access table for a fictional small shop with roles *owner*, *cashier* and *delivery driver* and resources *sales records*, *stock list*, *bank account* and *customer phone list*.
4. **Short answer (80–120 words):** why is turning off antivirus “to make the computer faster” a bad idea?

**Marking (10 points):** poster 3 • account plan 2 • access table 3 • short answer 2.

---

# Week 3 — Network Defense
## Days 7–9: Protect networks, read traffic and test only with permission

**Phase:** Protection and Defense (part 2)  
**Duration:** 3 training days / 12 contact hours (9:00 AM – 1:00 PM)  
**Audience:** Beginners who completed Weeks 1–2  
**Approach:** Diagramming • Sample packet analysis • Written scope

> **Week 3 theme:** Separate what should be separate, observe network activity carefully and never test without permission.

## Week 3 learner outcomes

By the end of Week 3, learners should be able to:
1. Describe basic network segmentation, Wi-Fi security and VPN purpose.
2. Read instructor-provided packet evidence in Wireshark.
3. Explain what encryption in transit does and does not prove.
4. Write and follow a written test scope (rules of engagement).

### Three-day plan

| Day | Lesson | Practicals | End-of-day extras |
|---|---|---|---|
| 7 | Firewalls, Wi-Fi and VPNs | 15–16 | Collect Assignment 2 |
| 8 | Packet analysis | 17–18 | — |
| 9 | Authorized security testing | 19–20 | Lab 3 • Quiz 3 • Assignment 3 |

## Day 7 — Network security, Wi-Fi and VPNs

### Lecture notes

#### Thinking about networks as places

Last week we protected people and devices. This week we protect the roads that connect them. Imagine an office building. There is a front door to the street (the internet), a reception area where visitors wait, staff offices and a locked records room. A well-run building does not let visitors walk straight into the records room. Networks should be organised in the same way.

#### Firewalls

A **firewall** is a gatekeeper that allows or blocks network traffic according to rules. A **network firewall**, often built into the router or a dedicated device, sits between networks such as the office and the internet, and controls what can pass between them. A **host firewall** runs on an individual computer and protects that one device, which matters when a laptop is used on many different networks. A typical rule set allows people inside to start connections to websites, but blocks strangers on the internet from starting connections into the office. Firewalls are powerful, but only as good as their rules; a rule that allows everything is no protection at all.

#### Segmentation

**Segmentation** means splitting a network into separate parts so that a problem in one part does not spread easily to the others. A very common and effective example is a separate **guest network**. Visitors' phones and laptops may be infected or simply unknown, so they get internet access but cannot reach staff computers, printers or the file server. Larger organisations separate further: finance systems apart from classrooms, security cameras apart from office laptops. If an attacker or a worm gets into one segment, segmentation slows them down and limits what they can reach.

#### Wi-Fi security

Wireless networks broadcast through walls, so anyone nearby can try to connect. Wi-Fi security settings decide who can join and whether the traffic in the air is encrypted. Modern networks should use **WPA2** or, better, **WPA3**. Older options such as WEP are broken and should not be used. The Wi-Fi password should be long and shared only with people who need it.

The router also has a separate **administrator password**, used to log into its settings page. This is different from the Wi-Fi password, and it is far more powerful: whoever knows it can change every setting, see connected devices or turn off protections. Many routers ship with default admin passwords such as “admin,” which are published online, so changing it is one of the first things a careful owner does. Routers also need **firmware updates**, just like computers, and features that are not needed should be switched off.

#### Public Wi-Fi and VPNs

Free Wi-Fi at a café, hotel or event is convenient, but you do not know who runs it or who else is connected. Sensitive activities such as banking are safer over your mobile data or a trusted network. A **virtual private network (VPN)** creates an encrypted tunnel from your device to a VPN server run by your organisation or a trusted provider. On untrusted Wi-Fi, this hides your traffic from people on the same network. Organisations also use VPNs so staff can reach internal systems from home, ideally protected with MFA.

However, a VPN is not magic. It does not make you anonymous; the VPN provider can still see your traffic. It does not stop you from visiting a phishing website or downloading malware. And a free VPN app from an unknown company may itself be collecting your data. Treat a VPN as one useful control, not a shield against everything.

#### Summary

Firewalls filter traffic by rules, segmentation keeps groups of devices apart, Wi-Fi needs modern encryption and a changed router-admin password, and VPNs encrypt traffic to a trusted endpoint without making you invisible or safe from every threat. In the practicals you will draw a safer small-office network and review Wi-Fi settings without changing them.

### Live scenario — “Can I have the staff Wi-Fi password?”

A visitor waiting in a school office asks for the staff Wi-Fi password because their phone data has run out. Ask: what could happen if visitors join the staff network? Good answers: offer the separate guest network, never share the staff or router-admin password, and tell the responsible staff member if no guest network exists.

### Practical 15 — Draw a safer small-office network

1. Draw a box for the internet and connect it to a router/firewall.
2. Add a staff network with work computers and a separate guest Wi-Fi network.
3. Add a server only if the office needs one; label who should access it.
4. Show that guest Wi-Fi should not reach staff devices or the server.
5. Add a note: WPA2/WPA3, strong router-admin password, updates and MFA for remote access.

**Check:** Learner can explain why guest and staff access should be separated.

### Practical 16 — Review the Wi-Fi settings without changing them

1. Ask permission before opening the home or classroom router settings. If permission is unavailable, use the trainer's screenshots.
2. Find the Wi-Fi security mode and identify whether it says WPA2 or WPA3. Do not record or share the Wi-Fi password.
3. Find the router administration page and check whether the default admin password has been changed; do not attempt to sign in if you do not own/manage it.
4. Look for a guest-network option and note whether guest access is separate.
5. Give the owner a short recommendation list; do not change router settings in class.

**Check:** Learner distinguishes a Wi-Fi password from the router administrator password.

## Day 8 — Packet analysis with Wireshark

### Lecture notes

#### Information travels in packets

When you send a WhatsApp message or load a web page, the data does not travel as one big piece. It is broken into small chunks called **packets**. Think of each packet as an envelope. The outside of the envelope, called the **header**, carries information such as the sender's address, the destination address and which kind of service the data is for. The inside, called the **payload**, carries a piece of the actual content. The receiving device collects the packets and puts the content back together.

#### Protocols and ports

For devices to understand each other, they follow agreed rules called **protocols**. You have already met some. **IP** handles addressing and routing packets across networks. **TCP** makes sure data arrives completely and in order, which is useful for web pages and files. **UDP** is faster but does not guarantee delivery, which suits things like voice calls and DNS lookups. **DNS** turns names into addresses. **HTTP** carries web pages, and **HTTPS** is HTTP protected by encryption called **TLS**.

On a single computer, many services may be running at once, so traffic is directed to numbered **ports**, like numbered doors on a building. Web traffic usually uses port 80 for HTTP and port 443 for HTTPS, and DNS uses port 53. When defenders see traffic on an unexpected port, it is a reason to look more closely, though not proof of a problem.

#### Wireshark: a window onto the network

**Wireshark** is a free tool that captures and displays packets. Its screen has three main parts. The top pane lists packets one per row, with columns for time, source, destination, protocol and a short description. The middle pane shows the details of the selected packet, broken down layer by layer. The bottom pane shows the raw bytes. Because a busy network produces thousands of packets per minute, Wireshark offers **display filters**. Typing `dns` shows only name lookups; typing `tls` or `tcp.port == 443` shows encrypted web connections. Filtering is how analysts find the few packets that matter.

#### Privacy and the law

Capturing network traffic can reveal what websites people visit, and on unencrypted connections it can reveal messages or passwords. Capturing other people's traffic without permission is a serious privacy violation and can be illegal. That is why in this course we only open **sanitized sample captures** that the trainer has prepared. Professionals capture traffic only on networks they are responsible for, with authorisation, and they protect capture files as sensitive data.

#### What encryption hides, and what it does not

When you compare DNS and HTTPS packets today, you will notice an important difference. A DNS request often shows the name of the website being looked up in plain text. An HTTPS connection shows the source and destination addresses, but the page content, passwords and messages inside are encrypted and appear as unreadable data. This is why HTTPS matters: it protects data **in transit** from people watching the network.

But encryption only protects the journey. It says nothing about whether the destination is honest. Criminals can and do run phishing websites with HTTPS and a padlock icon. The padlock means “nobody in the middle can read this conversation,” not “this website is trustworthy.” Remember this distinction; it will appear in your quiz.

#### Summary

Data moves in packets with headers and payloads, follows protocols such as IP, TCP, UDP, DNS and HTTPS, and is delivered to numbered ports. Wireshark lets defenders inspect packets and use filters to focus. Packet captures are sensitive, so we use prepared samples only. In the practicals you will read a capture, find DNS requests and compare them with encrypted HTTPS traffic.

### Practical 17 — Read a prepared packet capture

**You need:** Wireshark and a sanitized capture supplied by the trainer. Do not capture shared Wi-Fi or other people's traffic.

1. Open Wireshark and choose **File → Open** to load the trainer's `.pcap` or `.pcapng` sample.
2. Click a packet and find the source, destination and protocol columns.
3. In the display-filter box, type `dns` and press Enter.
4. Select a DNS packet and identify the requested name in the details pane. Do not follow links or contact the address.
5. Clear the filter and write one sentence describing what a DNS request does.

**Check:** Learner can tell source, destination and protocol apart.

### Practical 18 — Compare DNS and HTTPS observations

**Use the same trainer-provided capture as Practical 17.**

1. Type `dns` in Wireshark's display-filter box and observe a name lookup.
2. Replace the filter with `tls` or `tcp.port == 443` and observe a secure web connection if the sample contains one.
3. Compare what is visible: DNS may show the requested name; encrypted web content should not appear as ordinary readable page text.
4. Record the source, destination and protocol for one example of each.
5. Explain why encryption helps protect data in transit but does not prove that a website is trustworthy.

**Check:** Learner avoids claiming that HTTPS means a site is honest or harmless.

## Day 9 — Ethical security testing and scope

### Lecture notes

#### The difference between a tester and a criminal

Security testing means deliberately looking for weaknesses so they can be fixed before criminals find them. Companies hire **penetration testers**, sometimes called ethical hackers, to do this. The techniques a tester uses can look similar to an attacker's. The difference is **authorisation**. A tester has written permission from the owner of the system, a clearly defined scope and an agreed way to report findings. Without that permission, the same activity is an attack, regardless of intentions. “I was only trying to help” is not a defence in law.

#### Scope and rules of engagement

Before any test begins, the owner and the tester agree on the **scope**: exactly which systems may be tested, by IP address or name, and which are excluded. They also agree **rules of engagement**: what activities are allowed, such as scanning but not changing data; the dates and times of testing; who supervises; how to contact the owner; and how to stop immediately if something unexpected happens, such as a system slowing down. This is written down and signed. Anything not listed is out of scope. Just because a system is reachable on the internet does not mean you are permitted to touch it.

#### Kinds of security assessment

A **vulnerability scan** uses automated tools to look for known weaknesses, such as out-of-date software or open services, and produces a report. A **penetration test** goes further, with skilled people trying to show what an attacker could actually achieve, always within the agreed limits. **Configuration reviews** check settings against good practice. In this course we stay at the beginner, observation level: we learn how assessments are planned and reported, and we observe only our own computers.

#### Discovery tools such as Nmap

**Nmap** is a well-known tool that discovers devices on a network and the **ports** they have open. An open port means a service is listening, like a door that answers when you knock. Knowing which doors are open helps owners close the ones they do not need. Because Nmap sends traffic to the target, scanning systems you do not own can disrupt them and is treated as hostile. Today, if Nmap is already installed, you may scan only `127.0.0.1`, your own computer, under supervision. “No open ports” is a perfectly good result.

#### Responsible disclosure

Sometimes people find a weakness by accident, for example noticing that a website shows other users' information. The ethical response is not to explore further or tell friends, but to stop and report it privately to the owner through their official contact or security reporting page, describing what you saw without exploiting it. This is called **responsible disclosure**. Many organisations welcome such reports, and some run **bug bounty** programmes that reward researchers who follow their published rules.

#### Bringing the week together

This week we organised networks with firewalls and segmentation, secured Wi-Fi, learned what VPNs can and cannot do, looked inside packets with Wireshark and learned the rules that make testing ethical and legal. In today's lab you will review a fictional community center's network using a prepared capture, write a short scope and recommend improvements. Then you will take the Week 3 quiz and receive your assignment.

### Practical 19 — Write rules of engagement for a tiny lab

1. Name one computer that the instructor owns or has explicitly approved as the practice target.
2. Write the exact target, activity, date/time and person supervising it.
3. List what is not allowed: other devices, other networks, password guessing, exploitation or data changes.
4. Write how to stop the exercise and who to contact if anything unexpected happens.
5. Ask the trainer to approve the scope before using any discovery tool.

**Check:** Learner understands that “it is online” does not mean “I have permission.”

### Practical 20 — Observe only your own computer

**Optional, trainer-supervised command exercise. Run only against `127.0.0.1`, your own computer.** If Nmap is not already installed, do not install it for this class; complete the worksheet instead.

1. Confirm with the trainer that the target is exactly `127.0.0.1` (your own computer).
2. Open Terminal or Command Prompt on your own device.
3. If Nmap is already installed, type `nmap 127.0.0.1` and wait for it to finish. Do not add other addresses or options.
4. Record only the ports the tool reports as open, if any. “No open ports” is a valid result.
5. Close the terminal and explain that the observation is limited to the approved local computer.

**Alternative:** interpret an instructor-provided sample scan report and recommend one safe follow-up question.

**Check:** Learner stays exactly within the approved target.

## Week 3 Practical Lab — Small office network review (11:35 – 12:20)

**Scenario:** a fictional community center has staff laptops, a printer, a small file server and public guest Wi-Fi. The trainer provides a written description, an IP-to-network map (for example, `192.168.10.x = staff`, `192.168.20.x = guest`) and a sanitized packet capture.

1. **Diagram:** draw the community center's network, showing the router/firewall, staff network, guest network, printer and server.
2. **DNS evidence:** open the capture in Wireshark, filter `dns`, and record three requested names and the source address of each.
3. **Encrypted traffic:** filter `tls` and record one destination and protocol. Note that page content is not readable.
4. **Segment check:** using the trainer's IP map, write which network (staff or guest) each recorded source belongs to. Mark anything that looks like a guest device reaching the server as “to verify” — do not conclude it is an attack.
5. **Scope:** write a three-line rules of engagement for an approved follow-up check by the center's IT owner.
6. **Recommendations:** list three improvements (for example WPA3, guest isolation, router-admin password change).

**Check:** Every observation is linked to the capture or the trainer's description, and no live network is touched.

## Week 3 Quiz (12:20 – 12:40)

1. Why should guest Wi-Fi be separated from the staff network?
   A. Guest Wi-Fi is always faster  B. So guests cannot reach staff devices or the server  C. To save electricity  D. Because WPA3 requires it
2. Which statement about a VPN is true?
   A. It makes you completely anonymous online  B. It creates an encrypted connection to a trusted VPN service or organization  C. It replaces antivirus  D. It makes every website safe
3. Which Wireshark display filter shows website name lookups?
   A. `http`  B. `arp`  C. `dns`  D. `icmp`
4. A website uses HTTPS. What does that tell you?
   A. The site is honest  B. Data in transit is encrypted, but the site may still be untrustworthy  C. The site has no malware  D. The government approved the site
5. Before running a discovery tool such as Nmap against a computer, you must have:
   A. A fast internet connection  B. Written permission and a defined scope  C. The target's administrator password  D. A VPN

## Week 3 Assignment — Safer network design

**Due:** start of Day 10 (Week 4).

1. **Network design:** draw a safer network for a fictional small clinic with reception computers, a records server, staff Wi-Fi and patient guest Wi-Fi. Label which groups may talk to which.
2. **Wi-Fi recommendations:** write five recommendations for the clinic owner in plain language (security mode, passwords, guest network, updates, remote access with MFA).
3. **Rules of engagement:** write a one-page scope document for a fictional approved check of the clinic's reception PC: target, activities allowed, not allowed, time window, supervisor and stop procedure.
4. **Explain (100–150 words):** what can and cannot be learned from a DNS packet compared with an HTTPS (TLS) packet?

**Marking (10 points):** design 3 • recommendations 2 • scope document 3 • explanation 2.

---

# Week 4 — Application and Data Security
## Days 10–12: Prioritize weaknesses, understand web risks and protect data

**Phase:** Detection and Application Security (part 1)  
**Duration:** 3 training days / 12 contact hours (9:00 AM – 1:00 PM)  
**Audience:** Beginners who completed Weeks 1–3  
**Approach:** Sample-based investigation • Defensive review • Clear reporting

> **Week 4 theme:** Identify meaningful weaknesses and protect information without overstating what the evidence shows.

## Week 4 learner outcomes

By the end of Week 4, learners should be able to:
1. Describe the vulnerability-management cycle and prioritize a sample finding.
2. Explain basic web requests, responses, sessions and access-control risks.
3. Distinguish encryption, hashing and encoding.
4. Use a file hash to check whether contents changed.

### Three-day plan

| Day | Lesson | Practicals | End-of-day extras |
|---|---|---|---|
| 10 | Vulnerability management and risk | 21–22 | Collect Assignment 3 |
| 11 | Web and application security | 23–24 | — |
| 12 | Cryptography and data protection | 25–26 | Lab 4 • Quiz 4 • Assignment 4 |

## Day 10 — Vulnerability management and risk

### Lecture notes

#### What a vulnerability really is

A **vulnerability** is a weakness in software, hardware, configuration or process that could be used to cause harm. Some are coding mistakes, such as a website that fails to check whether a user is allowed to see a page. Others are configuration problems, such as a default password left unchanged, or process problems, such as no one being responsible for updates. Vulnerabilities are normal: every large piece of software has them. What matters is how an organisation finds and handles them.

#### How vulnerabilities become public

When researchers or vendors discover a security flaw in widely used software, it is usually given a **CVE** identifier, such as `CVE-2024-12345`. CVE stands for Common Vulnerabilities and Exposures, and the number gives everyone a shared name for the same problem. The vendor typically releases a **patch** to fix it. A severity score, commonly using the **CVSS** system on a scale from 0 to 10, describes how technically serious the flaw is: how easy it is to exploit, whether it needs a login, and what could be affected.

A vulnerability that criminals exploit before a fix exists is called a **zero-day**. These attract headlines, but most real-world compromises use old, well-known vulnerabilities on systems that were never updated.

#### The vulnerability management cycle

Good organisations treat vulnerabilities as a continuous cycle with five stages. First they **find** possible weaknesses, through scanning, vendor announcements, testing or reports. Next they **validate**, checking whether the finding is real and actually applies to their system, because scanners sometimes produce **false positives**. Then they **prioritise**, deciding what to fix first. Then they **remediate**, by patching, changing a setting or adding another control. Finally they **verify** that the fix worked. Then the cycle begins again, because new vulnerabilities appear every week.

The cycle depends on an **asset inventory**: a list of what systems exist, who owns them and how important they are. You cannot protect, or even scan, what you do not know you have.

#### Prioritising with context

A severity score is useful, but it is not the same as business risk. A “critical” flaw on an old printer that is unplugged from the network may matter less than a “medium” flaw on a public website that handles student logins. When prioritising, ask whether the system is exposed to the internet, how valuable the asset and its data are, whether attackers are actively exploiting the flaw, whether a fix is available, and what other controls already reduce the risk. A simple method you will use today is to rate **likelihood** from 1 to 3 and **impact** from 1 to 3 and multiply them. The number does not predict the future; it helps a team discuss and order its work.

#### Reporting findings honestly

A finding report should separate **facts**, what the evidence shows, from **assumptions**, what you think might be true. It should name the asset and owner, describe the weakness in plain language, explain the possible impact, recommend a fix and describe how to verify it. Never present an unverified scanner result as proof that a system has been hacked. Honest, careful reports build trust with the people who must do the fixing.

#### Summary

Vulnerabilities are normal weaknesses that need continuous management: find, validate, prioritise, remediate and verify. CVE numbers name them, CVSS scores describe technical severity, and context determines real priority. In the practicals you will prioritise a made-up weakness and read a trainer-provided scan report.

### Live scenario — “The scanner says critical!”

A volunteer runs an approved scan and sees a “critical” result on an old office printer that is not connected to the internet. Another “medium” result is on the public website. Ask: which should be looked at first, and what extra information is needed? There is no single right answer — the point is to consider exposure, asset value and evidence before deciding.

### Practical 21 — Prioritize a sample weakness

**You need:** this made-up finding: “The public school website is running old software. The site contains a public timetable, but no student records.”

1. Write down the asset: the public school website.
2. Write the weakness: old software that may contain known security problems.
3. Rate likelihood from 1 (unlikely) to 3 (likely) and impact from 1 (small) to 3 (serious). Explain your choices; there is no exact score expected.
4. Multiply the numbers for a simple priority score, then note why a real team would need more evidence.
5. Recommend a safe next step: owner confirms the software and plans an update using the approved process.

**Check:** Learner explains that a score helps organize work but is not proof of compromise.

### Practical 22 — Read an instructor-provided scan report

**Do not scan a real website. Use only the report supplied by the trainer.**

1. Find the asset name and scan date in the report.
2. Find one finding and copy its title, severity and evidence into a worksheet.
3. Mark each statement as a fact from the report or an assumption.
4. Write one question needed to validate the finding, such as “Is this service reachable from the internet?”
5. Write a remediation recommendation for the system owner, then state how the team could verify it was fixed.

**Check:** Learner does not try to exploit or retest a system outside the approved scope.

## Day 11 — Web and application security

### Lecture notes

#### How the web works

When you open a website, your browser is the **client** and the computer hosting the website is the **server**. The browser sends a **request**, and the server sends back a **response** containing the page, images and scripts. This conversation follows the **HTTP** protocol, and when encrypted, **HTTPS**.

Every request goes to a **URL**. Take `https://portal.example.edu/results?id=105`. The `https` part is the protocol, `portal.example.edu` is the domain name, `/results` is the path to a particular page and `?id=105` is a parameter that passes information to the server. Learning to read URLs helps you spot phishing links and understand web vulnerabilities.

#### Methods, status codes and headers

Requests use **methods** that describe the action. **GET** asks for information, such as loading a page. **POST** sends information, such as submitting a login form. Responses include a **status code** describing the result. Codes in the 200s mean success, with **200 OK** the most common. The 300s are redirects to another location. The 400s are client errors: **401** means you need to log in, **403** means forbidden and **404** means not found. The 500s are server errors. Both requests and responses also carry **headers**, extra lines of information such as the browser type or instructions about caching and security.

You can watch all of this happening using your browser's **developer tools**, in the Network tab. Today you will look, but not change or resend requests.

#### Cookies and sessions

HTTP on its own has no memory; each request is separate. To remember that you have logged in, websites give your browser a **cookie** containing a **session** identifier. Your browser sends it back with every request, and the server recognises you. This is convenient but means the session cookie is valuable: anyone who steals it may be able to act as you. That is one reason to log out on shared computers and to avoid suspicious browser extensions.

#### Common web risks

Security organisations such as OWASP publish lists of the most common web application risks. Three are important for beginners.

**Broken access control** is consistently near the top. It happens when the server does not properly check whether the logged-in user is allowed to see or do something. For example, if changing `id=105` to `id=106` in a URL shows another learner's results, the server is trusting the user instead of checking permissions.

**Injection** happens when a website takes text a user typed and treats it as instructions, for example as part of a database command. This can let an attacker read or change data they should not. The defence is **input validation**, checking that input is the expected type and length, together with safe programming methods that keep data separate from commands.

**Weak authentication** includes allowing very weak passwords, no protection against repeated guessing and no MFA option.

In this course, we only describe these risks and their defences using screenshots or a training app in the course lab. Typing attack text into real websites is illegal and harmful.

#### The defender's principle

The single most important web security principle for beginners is this: **the server must check everything**. Anything coming from the browser, whether a form field, a URL parameter or a cookie, can be changed by the user. Hiding a button or greying out a field is not security. The server must confirm who the user is and whether they are allowed to perform each action, every time.

#### Summary

Browsers send requests and servers send responses using HTTP methods, status codes, headers and cookies. Broken access control, injection and weak authentication are common web risks, and the defence is for the server to validate input and check permissions on every request. In the practicals you will inspect real requests in developer tools and review a safe example of a weak access rule.

### Practical 23 — Inspect a safe web page in the browser

1. Open a familiar, trusted website by typing its known address. Do not log in or enter personal details for this exercise.
2. Point to the address bar and identify `https` and the site name.
3. Open browser developer tools: press `F12` or right-click the page and choose **Inspect**.
4. Select **Network**, reload the page, and click one request. Find its method and status code if visible.
5. Close developer tools. Write what a request and response are in your own words. Do not change or replay requests.

**Check:** Learner knows that seeing HTTPS alone does not establish that a site is legitimate.

### Practical 24 — Review a safe web-app example

**Use:** a trainer-provided screenshot, worksheet or intentionally vulnerable training app hosted in the course lab. Do not test a public site.

1. Identify the sign-in page, a user input box and the page that should be private.
2. For each, ask: “Who should be allowed to see or change this?”
3. Review the supplied example of a weak access rule or unsafe input. Do not enter attack strings or attempt to bypass it.
4. Describe the problem in plain language, such as “A learner should not be able to view another learner's record.”
5. Recommend checking the user's permission on the server and safely validating input. Give the note to the trainer.

**Check:** Learner can describe the risk and a defensive fix without attempting exploitation.

## Day 12 — Cryptography and data protection

### Lecture notes

#### Secrets through history

People have hidden messages for thousands of years, from simple letter-shifting codes used by ancient armies to the cipher machines of the Second World War. Modern **cryptography** does the same job with mathematics and computers, and it protects almost everything you do online: banking, messaging, logging in and browsing.

#### Encryption

**Encryption** turns readable information, called **plaintext**, into scrambled **ciphertext** using a **key**. Only someone with the correct key can turn it back. If a thief steals an encrypted laptop or captures encrypted Wi-Fi traffic, they get ciphertext that is useless without the key.

There are two main families. **Symmetric encryption** uses the same key to lock and unlock, which is fast but raises the question of how to share the key safely. **Asymmetric encryption**, also called public-key cryptography, uses a pair of keys: a **public key** that anyone can use to lock a message for you, and a **private key** that only you keep, which unlocks it. HTTPS cleverly uses both: asymmetric cryptography to agree on a key safely, then fast symmetric encryption for the rest of the conversation. Messaging apps that offer **end-to-end encryption** use similar ideas so that only the people in the chat can read messages.

#### Hashing

**Hashing** is different. A hash function takes any input, a word, a file or a whole movie, and produces a fixed-length string of characters called a **hash**, like a fingerprint. The same input always produces the same hash, but changing even one character produces a completely different hash, and you cannot reverse a hash to get the original data.

Hashes are used to check **integrity**. Software publishers often list the SHA-256 hash of their downloads. If the hash of your downloaded file matches the published one, the file has not been changed; if it differs, something has changed, perhaps corruption or tampering. A hash tells you *that* something changed, not *who* changed it or *why*. Well-designed systems also store passwords as special slow hashes rather than as plain text, so that a stolen database does not immediately reveal everyone's password.

#### Encoding is not protection

**Encoding**, such as Base64, converts data into a different format so it can be stored or transmitted, for example turning a picture into text characters for an email. Anyone can decode it without a key. Encoding is not secrecy. If you see a password “protected” only by Base64, it is not protected at all.

#### Protecting data at rest and in transit

Data **in transit** is moving across a network and is protected by encryption such as HTTPS or a VPN. Data **at rest** is stored on a disk, phone or cloud service and is protected by device encryption, access permissions and physical security. Both matter.

Availability needs protection too. **Backups** protect against accidental deletion, hardware failure and ransomware. A helpful guideline is the **3-2-1 rule**: keep three copies of important data, on two different types of storage, with one copy kept somewhere else, such as offline or in a separate location. Test backups by actually restoring a file from time to time. Finally, when old devices are sold or thrown away, sensitive data should be **securely deleted**; simply deleting files or emptying the recycle bin often leaves data recoverable.

#### Bringing the week together

This week you learned to manage vulnerabilities with context, to understand how the web works and where it commonly fails, and to tell encryption, hashing and encoding apart. In today's lab you will verify which of two files matches a published hash, observe a real web request and write a professional finding report about a fictional web weakness. Then you will take the Week 4 quiz and receive your assignment.

### Everyday example

A learner downloads a free study app from an unofficial website. The official site publishes a SHA-256 hash for its genuine download. Comparing the hashes shows whether the file is the same as the official one — but only if the hash came from the official source.

### Practical 25 — Compare file hashes

1. Create a practice text file named `hash-practice.txt` containing `Cybersecurity class sample`.
2. On Windows, open PowerShell in the folder and run `Get-FileHash .\hash-practice.txt -Algorithm SHA256`. On Linux, open Terminal in the folder and run `sha256sum hash-practice.txt`.
3. Copy the hash into your worksheet. Do not treat the hash as a password.
4. Change one character in the file, save it, and calculate the hash again.
5. Compare the two values. Explain that a changed hash indicates the file contents changed, but does not tell you who changed them.

**Check:** Learner can distinguish a hash from encryption.

### Practical 26 — Protect a practice file

1. Create a document containing made-up information only, such as a pretend event plan.
2. Save it inside a clearly named practice folder on your own device.
3. Make a second copy in a separate practice folder or instructor-approved backup location.
4. Review who can access the folder using the system's sharing/permissions page; do not grant access to other people during class.
5. Write which protection addresses access, which addresses accidental loss and why secure deletion matters for real sensitive data.

**Check:** Learner names one protection for data at rest and one for data availability.

## Week 4 Practical Lab — Verify a download and report a finding (11:35 – 12:20)

**You need:** two practice files from the trainer (`toolkit-readme-A.txt` and `toolkit-readme-B.txt`, one of which has been altered), the “published” SHA-256 hash written on the board, a browser, and a trainer-provided screenshot of a fictional web app.

1. **Hash check:** calculate the SHA-256 hash of both files (`Get-FileHash` on Windows or `sha256sum` on Linux). Record which file matches the published hash and which does not.
2. **Explain:** write one sentence on what the mismatch proves (contents differ) and what it does not prove (who changed it or why).
3. **Web request:** open developer tools on a trusted site, reload, and record the method and status code of the first request.
4. **Finding review:** the screenshot shows a fictional school app where changing the number in `.../record?id=105` to `id=106` displays another learner's record. Name the weakness (broken access control). Do not try this on any real site.
5. **Prioritize:** rate likelihood (1–3) and impact (1–3), multiply, and explain your scores.
6. **Report:** write a half-page finding with title, asset, evidence, priority score, recommended fix (server checks the user's permission for every record) and how to verify the fix.

**Check:** Learner correctly identifies the altered file, describes the web weakness defensively and keeps facts separate from assumptions.

## Week 4 Quiz (12:20 – 12:40)

1. What is the correct order of the vulnerability-management cycle?
   A. Remediate → find → verify → validate → prioritize  B. Find → validate → prioritize → remediate → verify  C. Prioritize → find → remediate → validate → verify  D. Find → remediate → prioritize → verify → validate
2. A severity score for a vulnerability:
   A. Is the full business risk  B. Proves the system was hacked  C. Describes technical characteristics, not the full business risk  D. Is the same for every organization
3. What does *broken access control* mean?
   A. The website is offline  B. A user can reach information or actions they should not  C. The password is too short  D. The page loads slowly
4. Which technique creates a fixed-length fingerprint used to compare data?
   A. Encoding  B. Encryption  C. Hashing  D. Compression
5. Which statement about encoding (such as Base64) is true?
   A. It is strong secret protection  B. It needs a secret key  C. It changes the representation of data but does not keep it secret  D. It is the same as hashing

## Week 4 Assignment — Vulnerability and data protection report

**Due:** start of Day 13 (Week 5).

1. **Finding report:** using this fictional finding — “The school library computer runs an operating system that no longer receives security updates; it is used to search the catalogue and is connected to the school network” — write a report with asset, weakness, likelihood × impact score, facts versus assumptions, recommendation and verification step.
2. **Compare table:** make a table comparing encryption, hashing and encoding with one everyday example of each and whether it keeps data secret.
3. **Home hash practice:** create two practice text files that differ by one character, calculate both SHA-256 hashes and paste the command and results (practice files only).
4. **Short answer (80–120 words):** why should a learner never “test” a weakness on a real website, even to prove it exists?

**Marking (10 points):** finding report 4 • comparison table 2 • hash practice 2 • short answer 2.

---

# Week 5 — Detection and Response
## Days 13–15: Review online services, read evidence and respond calmly

**Phase:** Detection and Application Security (part 2) / Response  
**Duration:** 3 training days / 12 contact hours (9:00 AM – 1:00 PM)  
**Audience:** Beginners who completed Weeks 1–4  
**Approach:** Account review • Log reading • Tabletop response

> **Week 5 theme:** Notice what is unusual, separate facts from guesses and follow the response plan.

## Week 5 learner outcomes

By the end of Week 5, learners should be able to:
1. Review account, cloud-sharing and email-security settings responsibly.
2. Read a simple log and create a fact-based alert-triage note.
3. Describe incident-response stages and know when to escalate.
4. Record a clear incident record with observed facts and next actions.

### Three-day plan

| Day | Lesson | Practicals | End-of-day extras |
|---|---|---|---|
| 13 | Cloud, email and online services | 27–28 | Collect Assignment 4 |
| 14 | Monitoring, logs and SOC basics | 29–30 | — |
| 15 | Incident response and containment | 31–32 | Lab 5 • Quiz 5 • Assignment 5 |

## Day 13 — Cloud, email and online service security

### Lecture notes

#### What the cloud really is

“The cloud” simply means using computers, storage and software that run in someone else's data center, reached over the internet. When you use Gmail, Google Drive, Microsoft 365, WhatsApp backups or an online school management system, you are using cloud services. You do not manage the servers; the provider does. This is convenient and often more secure than a server in a dusty cupboard, but it changes who is responsible for what.

#### Shared responsibility

Cloud security follows a **shared responsibility model**. The provider is responsible for the security *of* the cloud: the buildings, hardware, networks and the core software platform. The customer is responsible for security *in* the cloud: who has accounts, how strong their sign-in protection is, how files are shared and what data is uploaded. Most cloud data leaks are not caused by providers being hacked; they are caused by customers misconfiguring sharing or losing control of an account. A world-class data center cannot protect a folder that its owner has shared with “anyone with the link.”

#### Sharing settings

Cloud storage usually offers several sharing levels: private to the owner, shared with named people, shared with everyone in an organisation, or shared with **anyone who has the link**. The last option is convenient but risky, because links get forwarded, posted in groups and indexed. Good practice is to share with named people, give view-only access when editing is not needed, set expiry dates where possible and review old shares regularly. Only remove access from files you own; for organisation files, report concerns to the owner.

#### Signs of account takeover

When criminals take over an email account, they often try to stay hidden and keep access. Watch for sign-ins from unfamiliar devices or locations, password reset emails you did not request, changed recovery phone numbers, messages in the Sent folder you did not write, and especially **forwarding rules** that silently copy your incoming email to another address. Another risk is **third-party app access**: when you click “Sign in with Google” or allow an app to read your mailbox, that app may keep access until you remove it. Account security pages let you review recent activity, connected apps, recovery options and forwarding settings.

#### Protecting email at the organisation level

Organisations also protect email using technical standards that help receiving servers check whether a message really came from the claimed domain. You may hear the names **SPF**, **DKIM** and **DMARC**. You do not need to configure them in this course, but you should know that they make it harder for criminals to send emails that pretend to come from your school's or company's domain. They do not stop lookalike domains, so human vigilance is still needed.

#### Responding to something unfamiliar

If you see an unfamiliar sign-in, forwarding rule or connected app on your own account, do not panic and do not click links in alert emails. Go to the provider's official website or app yourself, review the activity, change your password if advised, sign out other sessions, check MFA and recovery details, and report it to your IT team if it is a work or school account. If something looks wrong on someone else's account, report it to the owner rather than changing it yourself.

#### Summary

Cloud services shift some security work to providers, but customers remain responsible for accounts, sharing and data. Over-broad links, unknown forwarding rules and forgotten app permissions are common risks. In the practicals you will review sharing on a dummy file and walk through your own account's security settings.

### Everyday example

A school stores a class list in a cloud folder. If “anyone with the link” can view it, the risk is unnecessary exposure. Use a private dummy file to practise, share it only with named test accounts, then remove the sharing link.

### Practical 27 — Safely review cloud sharing

**Use:** a practice account or a personal account with a dummy file only. Do not upload real personal or school records.

1. Create a file that says `Practice document - no personal information`.
2. Open the service's sharing settings and check whether access is private, named people only or anyone with a link.
3. Keep the file private. If it is already shared, remove unneeded access only if you own the file; otherwise ask the owner.
4. Find the setting for download, expiry or link access if available; do not change organization-owned settings.
5. Delete the dummy file or leave it private, then write what the service owner protects and what the user must protect.

**Check:** Learner can describe shared responsibility and identify an overly broad link.

### Practical 28 — Review account and email security options

1. Open the official settings page of your own email or practice account.
2. Locate MFA, recovery options, recent sign-ins and forwarding rules. Do not share the screen if private details are visible.
3. Check whether you recognize the recovery method and recent sign-ins; do not remove anything you do not understand.
4. If a forwarding rule looks unfamiliar, take a screenshot only if allowed and report it to the account owner/support team.
5. Sign out of the practice session and write one improvement to discuss with the trainer.

**Check:** Learner knows to investigate unfamiliar account changes via the official provider or IT team.

## Day 14 — Security monitoring, logs and SOC basics

### Lecture notes

#### Logs: the memory of a system

Computers and applications keep records of what happens, called **logs**. A log entry usually contains a **timestamp**, the **user** or account involved, the **event**, such as a successful sign-in, a failed sign-in, a file deletion or a settings change, and the **source**, such as a device name or IP address. Operating systems, firewalls, web servers, email services and cloud platforms all produce logs. When something goes wrong, logs are often the only way to reconstruct what happened.

Time is critical. If different systems have different clocks or time zones, events can appear in the wrong order and lead to wrong conclusions. Analysts always check what time zone a log uses and whether clocks were synchronised.

#### Monitoring and alerts

A medium-sized organisation can generate millions of log lines per day, far more than people can read. **Security monitoring** uses tools to collect logs in one place and look for patterns that might indicate trouble. These tools are often called **SIEM** systems, for security information and event management. When a pattern matches a rule, for example many failed sign-ins followed by a success, or a login from two countries within minutes, the tool raises an **alert**.

Many alerts turn out to be harmless. A user who forgot their password after a holiday will produce several failed sign-ins. An alert that turns out to be harmless is a **false positive**. A real problem that produces no alert is a **false negative**, which is more dangerous because nobody notices. Analysts aim to reduce both.

#### The Security Operations Center

A **Security Operations Center (SOC)** is the team that watches alerts and responds. Entry-level analysts, often called tier 1, review incoming alerts, gather basic facts and decide whether to close, monitor or escalate. More experienced analysts investigate escalated cases in depth. The SOC works closely with IT teams and system owners, who usually perform actions such as resetting accounts.

#### Triage: sorting what matters

**Triage** is a word borrowed from hospitals, where nurses decide which patients need attention first. In security, triage means quickly working out what an alert is about and how urgent it is. A simple method is to write down **what** happened, **when**, **where** (which device or location) and **who** (which account), using only facts from the evidence. Then list possible explanations, both innocent and concerning, without deciding too early. Assign a priority. Escalate faster when the activity is unrecognised by the account owner, involves sensitive data or financial systems, or is followed by suspicious actions such as a new email forwarding rule.

#### Writing it down

Every alert worked on should produce a **ticket**: a written record of the facts, what was checked, what action was taken and who owns the next step. Good tickets are short, factual and understandable by someone who was not there. They never contain passwords. Clear documentation allows teams to hand over work between shifts and to learn from patterns over time.

#### Summary

Logs record events with timestamps, users, actions and sources. Monitoring tools turn patterns into alerts, many of which are false positives. SOC analysts triage alerts by separating facts from guesses, setting priority and escalating with clear tickets. In the practicals you will read a short sign-in log and perform a mini triage.

### Live scenario — “A strange sign-in alert”

A teacher sees an alert for a sign-in from an unfamiliar place. Ask what is known, what is only assumed and what safe checks come next. The teacher should use the service's official sign-in page, review recent account activity, change the password if the provider or IT team advises, revoke unknown sessions and report the alert. Do not click a link in an unexpected alert.

### Practical 29 — Read a simple security log

**Sample data:** `09:00, Amina, successful sign-in, classroom PC`; `09:04, Amina, failed sign-in, classroom PC`; `09:05, Amina, failed sign-in, classroom PC`; `09:06, Amina, successful sign-in, classroom PC`.

1. Copy the sample rows into a spreadsheet or table in a document.
2. Label the columns: time, user, event and device.
3. Circle the failed sign-ins and note how many occurred.
4. Write what you know (the failed attempts followed by a success) and what you do not know (who typed them or whether the user made a mistake).
5. Write a safe follow-up: confirm with the user or account owner and check the relevant official account/device logs.

**Check:** Learner separates observed evidence from a guess about cause.

### Practical 30 — Perform a mini alert triage

1. Read this trainer scenario: “An account had several failed sign-ins, then a successful sign-in. The owner says they were signing in from the classroom.”
2. Record **what, when, where, who** using only the facts supplied.
3. Choose a priority: low, medium or high, and explain the reason. Escalate if the sign-in was not recognized or sensitive access is involved.
4. List two safe next checks, such as account activity and endpoint alerts, performed by the authorized owner/IT team.
5. Write a two-sentence ticket update: facts, action taken and next owner.

**Check:** Ticket update contains only facts, an action and a named next owner.

## Day 15 — Incident response and containment

### Lecture notes

#### Events and incidents

Not every unusual thing is an emergency. An **event** is anything observable that happens on a system, such as a login or a file being opened. A **security incident** is an event, or series of events, that actually threatens or harms the confidentiality, integrity or availability of information, or breaks security policy. A single failed login is an event. An account being taken over and used to send fraudulent payment requests is an incident. Part of a defender's job is telling the difference calmly.

#### Why a plan matters

During an incident, people are stressed, information is incomplete and time feels short. Organisations that have planned ahead respond much better than those that improvise. An **incident response plan** says who is in charge, who must be contacted, how to communicate and what steps to follow. Widely used frameworks describe the same basic stages.

#### The incident response lifecycle

**Preparation** happens before anything goes wrong: having contacts and a reporting channel, training staff, keeping backups, enabling logging and practising with exercises.

**Detection and analysis** is noticing that something may be wrong and working out what is happening: what systems and data are affected, when it started and how serious it is. This is where good logs and good reports from users are essential.

**Containment** limits the damage while the investigation continues. Examples include disconnecting an infected laptop from the network, temporarily disabling a compromised account or blocking a malicious email sender. These actions are taken by the authorised IT or security team, because the wrong action at the wrong time can destroy evidence or disrupt important services.

**Eradication** removes the cause, such as deleting malware, closing the vulnerability that was used or removing an attacker's access.

**Recovery** restores normal operations safely, for example restoring files from clean backups, returning systems to service and monitoring closely in case the problem returns.

**Lessons learned** is the step that is most often skipped and most valuable. After the incident, the team meets without blame to ask what happened, what worked, what did not and what should change, such as a new control, a policy update or more training.

#### What a beginner should and should not do

If you notice a possible incident, your most important job is to **report quickly and accurately**. Note what you saw and when, keep any messages or screens as they are and tell the responsible person. Do not delete files, try to “clean” a computer yourself, confront the person you suspect or independently shut down business systems. Well-meant actions can destroy evidence and make the situation worse. Escalate immediately if personal data, money or safety-critical services may be involved.

#### Communication

Incidents involve people, not just computers. Staff may need instructions, management needs clear summaries, and sometimes customers, parents or regulators must be informed. Communication should be accurate, calm and approved, avoiding guesses and blame.

#### Bringing the week together

This week you learned to review cloud and email security, read logs and triage alerts, and follow the incident response lifecycle. In today's lab you will take a fictional sign-in log from first alert to a full incident record, deciding what deserves escalation and what does not. Then you will complete the Week 5 quiz and receive your assignment.

### Everyday example

If a school laptop is reported missing, the first response is not to guess who took it. Record when it was last seen, tell the responsible staff member, protect accounts that may have been signed in, preserve available records and follow the school's incident procedure.

### Practical 31 — Walk through an incident response

**Scenario:** A staff member reports an unexpected sign-in alert. No one knows yet whether the account was accessed by someone else.

1. Write **Prepare**: who is the IT contact and where is the reporting channel?
2. Write **Detect/Analyze**: what exactly did the alert say, and when did it arrive?
3. Write **Contain**: the authorized account owner/IT team may revoke unknown sessions or temporarily restrict the account; do not do this to someone else's account.
4. Write **Eradicate/Recover**: follow the provider/IT team's process to secure the account and restore normal access.
5. Write **Learn**: what control or training might reduce recurrence?

**Check:** Learner knows to report promptly and not independently alter another person's account.

### Practical 32 — Create a simple incident record

1. Open a new practice document and give the case a made-up ID, such as `CLASS-001`.
2. Record the reported time, device/account involved and who reported it (use pretend names).
3. Separate **observed facts** from **unconfirmed ideas**.
4. Record who was notified and what safe action was taken; do not include passwords or MFA codes.
5. Add the next action, the person responsible and a time to review it.

**Check:** A different learner can read the note and understand what happened without guessing.

## Week 5 Practical Lab — From alert to incident record (11:35 – 12:20)

**You need:** a spreadsheet app and this fictional sign-in log (the trainer can also hand it out as a file).

```
time,user,event,device,location
08:55,teacher-demo,successful sign-in,staffroom PC,school
09:10,student-demo,successful sign-in,classroom PC,school
09:12,student-demo,failed sign-in,classroom PC,school
01:58,office-demo,failed sign-in,unknown device,unrecognized
02:01,office-demo,failed sign-in,unknown device,unrecognized
02:03,office-demo,failed sign-in,unknown device,unrecognized
02:04,office-demo,successful sign-in,unknown device,unrecognized
02:10,office-demo,forwarding rule created,unknown device,unrecognized
```

1. **Organize:** paste the data into a spreadsheet, turn on filters and sort by user.
2. **Spot:** filter for failed sign-ins and count them per user. Highlight the rows that look unusual and write why (time, device, location, new forwarding rule).
3. **Triage:** record what, when, where and who for the `office-demo` activity. Assign a priority and explain it (a successful sign-in from an unrecognized device followed by a forwarding rule should be escalated).
4. **Respond:** write the six incident-response stages for this case, keeping all containment actions with the authorized account owner/IT team.
5. **Record:** create incident record `CLASS-005` with facts, unconfirmed ideas, who was notified, next action, owner and review time.
6. **Ticket update:** write a two-sentence update for the IT team.

**Check:** Learner escalates the correct activity, does not treat the single `student-demo` failure as an attack, and keeps facts separate from guesses.

## Week 5 Quiz (12:20 – 12:40)

1. A cloud file containing a class list is shared with “anyone with the link.” What is the best fix?
   A. Post the link in a group chat so everyone has it  B. Restrict sharing to named people who need it  C. Rename the file  D. Make a second public copy
2. You find an email forwarding rule you do not recognize. What should you do?
   A. Ignore it  B. Report it to the account owner or support team through official channels  C. Email the address in the rule  D. Delete the whole account
3. A log shows three failed sign-ins and then a success. What can you conclude for certain?
   A. The account was hacked  B. The user forgot their password  C. Those events were recorded; the cause still needs to be checked  D. Nothing happened
4. Which is the correct order of incident-response stages?
   A. Contain → prepare → learn → recover → detect → eradicate  B. Prepare → detect/analyze → contain → eradicate → recover → learn  C. Recover → contain → prepare → detect → learn → eradicate  D. Detect → learn → prepare → recover → contain → eradicate
5. A learner sees a warning after an unexpected download. What is a safe first action?
   A. Delete the file and say nothing  B. Forward the file to a friend to check  C. Stop using the file, note the time and warning, and tell the trainer/IT contact  D. Turn off antivirus and try again

## Week 5 Assignment — Incident handling pack

**Due:** start of Day 16 (Week 6).

1. **Cloud and account checklist:** write a ten-item checklist a family or school could use to review cloud sharing and email account security (MFA, recovery, sign-ins, forwarding rules, sharing links, and so on).
2. **Log triage:** using the Week 5 lab log, write a full triage ticket for the `office-demo` activity: facts, priority with reason, two safe next checks and next owner.
3. **Incident record:** write an incident record for this fictional case — “A staff member's laptop was left in a taxi; it was signed in to school email.” Include all six response stages and who should do what.
4. **Reflection (100–150 words):** why should a beginner not delete files or confront a suspected person during an incident?

**Marking (10 points):** checklist 2 • triage ticket 3 • incident record 3 • reflection 2.

---

# Week 6 — Evidence, Governance and Career Readiness
## Days 16–18: Preserve evidence, manage risk, communicate and complete the capstone

**Phase:** Response, Governance and Career Readiness  
**Duration:** 3 training days / 12 contact hours (9:00 AM – 1:00 PM)  
**Audience:** Beginners who completed Weeks 1–5  
**Approach:** Evidence handling • Policy writing • Team capstone

> **Week 6 theme:** Preserve reliable evidence, explain risk clearly and communicate useful next steps.

## Week 6 learner outcomes

By the end of Week 6, learners should be able to:
1. Explain hashes, chain of custody and basic privacy responsibilities.
2. Draft a simple acceptable-use rule and risk register.
3. Triage an alert and describe beginner cybersecurity career paths.
4. Present a concise, evidence-based incident summary to a technical or non-technical audience.

### Three-day plan

| Day | Lesson | Practicals | End-of-day extras |
|---|---|---|---|
| 16 | Forensics and evidence | 33–34 | Collect Assignment 5 |
| 17 | Governance, risk, privacy, security operations and careers | 35–38 | Capstone teams formed |
| 18 | Integrated capstone | 39–40 | Lab 6 (capstone) • Quiz 6 • Assignment 6 |

## Day 16 — Digital forensics and evidence

### Lecture notes

#### What digital forensics is

**Digital forensics** is the careful collection, preservation and examination of digital evidence to understand what happened. It is used in criminal cases, workplace investigations and security incidents. Forensic work must be done in a way that others can trust and, if needed, repeat. A conclusion is only as strong as the evidence and process behind it.

#### Kinds of digital evidence

Evidence can include files and documents, emails and chat messages, screenshots, log files from computers and servers, browser history, network captures, photos with their embedded information and the contents of a device's memory. Some evidence is **volatile**, meaning it disappears quickly; for example, the contents of memory are lost when a computer is switched off. That is one reason the first responder's instructions matter, and why beginners should not switch off or “fix” a device without guidance.

#### The core principles

Forensic practice rests on a few principles you can remember. **Preserve** the original: do not open, edit, rename, move, forward or delete it, because even opening a file can change its metadata. **Document** everything: what the item is, where it came from, when it was collected and by whom. **Work on a copy**: investigators make an exact, authorised copy and examine the copy, keeping the original safe. **Verify**: use hashes to prove the copy is identical to the original and that nothing has changed over time.

#### Hashes as evidence fingerprints

You calculated hashes in Week 4. In forensics, an investigator calculates the hash of the original evidence when it is collected and records it. Later, anyone can recalculate the hash; if it matches, the evidence has not changed. If it differs, something has altered it. The hash also confirms that a working copy matches the original. Remember the limits: a hash proves whether contents are the same, but it does not prove who created a file, whether its contents are true or what someone intended.

#### Chain of custody

A **chain of custody** is a written record that tracks every person who handled a piece of evidence, when, where and why, from the moment it was collected. If evidence is passed from a teacher to an IT officer to an investigator, each handover is recorded. Gaps in the chain make it hard to trust the evidence, because someone could argue it was changed along the way. Chain of custody forms are usually simple tables, and keeping them accurately is a skill that beginners can practise right away.

#### Describing without judging

When recording evidence, describe what it is, not what you think it means. Write “screenshot of an email from an external address requesting a password reset, received 09:14” rather than “proof that Musa hacked the account.” Conclusions come later, after analysis, and must be supported by evidence. This habit protects innocent people and makes your reports credible.

#### Summary

Digital forensics turns digital traces into trustworthy evidence through preservation, documentation, working on copies and verification with hashes. Chain of custody records every handover. In the practicals you will build an evidence inventory and use hashes to show that a copy matches its original and that a changed file no longer matches.

### Live scenario — “A learner reports a suspicious file”

A learner says a computer displayed a warning after an unexpected download. Ask what to do first. Safe answers: stop interacting with the file, do not forward or delete it, note the time and exact warning, tell the trainer/IT contact, and follow their containment instructions. Use a prepared screenshot in class; do not create malware or reproduce the event.

### Practical 33 — Inventory evidence without changing it

**Use:** a trainer-provided screenshot, sample log or dummy file only.

1. Make a table with evidence ID, description, source, collection time and collector.
2. Give the item an ID such as `E-01`; describe it without making a claim about guilt or cause.
3. Record where the trainer says it came from and who supplied it.
4. Do not rename, edit, delete, forward or upload the original item.
5. Ask the trainer where an authorized working copy should be stored.

**Check:** Learner explains why evidence should be preserved and handled consistently.

### Practical 34 — Calculate a practice-file hash

1. Create a dummy file named `evidence-sample.txt` containing `Practice evidence only`.
2. On Windows, open PowerShell in that folder and run `Get-FileHash .\evidence-sample.txt -Algorithm SHA256`. On Linux, run `sha256sum evidence-sample.txt` from Terminal in that folder.
3. Record the filename, hash, date/time and tool used in your evidence table.
4. Make a copy of the file and calculate the copy's hash. Confirm the values match.
5. Change one character in the copy and calculate its hash again. Record that the changed value indicates changed contents.

**Check:** Learner describes a hash as a comparison fingerprint, not proof of who created a file.

## Day 17 — Governance, risk, privacy, security operations and careers

### Lecture notes

#### Governance: setting the rules

Technology alone cannot keep an organisation secure; people need clear expectations. **Governance** is how an organisation decides its security direction, assigns responsibility and checks that things are being done. Its main tools are written documents. A **policy** is a high-level statement of what is expected, such as “all staff must use MFA for email.” A **standard** sets specific requirements, such as minimum passphrase length. A **procedure** gives step-by-step instructions, such as how to report a lost laptop. **Guidelines** offer helpful advice that is recommended but not compulsory. Good policies are short, written in plain language, say who they apply to and are actually followed. An acceptable-use policy, which you will draft today, tells people how they may and may not use the organisation's devices and network.

#### Risk management

Organisations cannot fix everything at once, so they manage risk deliberately. First they **identify** risks to their assets. Then they **assess** each risk by its likelihood and impact. Then they choose a **treatment**. They can **reduce** the risk by adding controls, such as MFA. They can **transfer** it, for example by buying insurance or using a provider. They can **avoid** it by stopping the risky activity altogether. Or they can **accept** it when the cost of acting is higher than the possible harm, as long as someone with authority makes that decision knowingly. The risk that remains after controls is called **residual risk**.

All of this is recorded in a **risk register**: a table listing each asset, risk, likelihood, impact, existing controls, owner and review date. The owner is important; every risk needs a named person responsible for deciding what to do about it.

#### Privacy and personal data

**Personal data** is any information about an identifiable person: names, phone numbers, addresses, photos, student records, health information and more. Privacy laws, such as Nigeria's Data Protection Act of 2023, require organisations to collect only the personal data they need, use it for clear purposes, protect it, keep it no longer than necessary and respect people's rights over their information. For a beginner, the practical rules are simple: do not collect more personal data than you need, do not share it with people who have no reason to see it, keep it protected and report any suspected leak promptly.

#### Security operations as a daily discipline

Bringing the course together, security operations is the daily work of monitoring alerts, triaging them, gathering evidence, escalating to the right owner and communicating clearly. A strong report always answers six questions: what is the **issue**, what is the **evidence**, what is the **impact**, what **action** has been or should be taken, who is the **owner**, and what is the **next step**. If a non-technical manager can read your report and know what to do, you have done your job well.

#### Careers in cybersecurity

Cybersecurity offers many paths, and not all of them involve hacking. A **SOC analyst** monitors and triages alerts. An **IT support technician** with security duties keeps devices updated and accounts safe, and is a common starting point. A **GRC assistant**, working in governance, risk and compliance, helps write policies, maintain risk registers and prepare for audits. A **security awareness trainer** teaches people to recognise threats. With experience, people move into roles such as incident responder, penetration tester, cloud security engineer or security manager.

Employers value curiosity, clear writing, honesty, careful attention to detail and the ability to explain technical things simply, often as much as technical skill. Entry-level certifications, such as ISC2 Certified in Cybersecurity or CompTIA Security+, can help show your knowledge. You can keep practising with free online learning platforms, legal practice labs and capture-the-flag competitions designed for learning. A **portfolio** of sanitized work, such as network diagrams, reports and risk registers from this course, shows employers what you can actually do.

#### Summary

Governance sets rules through policies, standards, procedures and guidelines. Risk management identifies, assesses and treats risks and records them in a register with owners. Privacy means handling personal data with care and purpose. Security operations depends on clear, evidence-based communication, and there are many career paths for people who build these habits. Today's four practicals will have you write a policy, build a risk register, triage an alert and start your portfolio. Capstone teams will be formed at the end of the session.

### Practical 35 — Draft a one-page acceptable-use rule

1. Create a document titled **Safe Use of School Devices**.
2. Write who the rule applies to: learners, staff and approved visitors.
3. Add five plain-language rules: use your own account, lock the screen, install only approved apps, report suspicious messages, and keep school information private.
4. Add one reporting contact role, such as “teacher or IT support”; do not invent a real person's contact details.
5. Ask a partner to read it and mark any words a beginner may not understand; replace those words with simpler ones.

**Check:** The policy says what to do and who it applies to, in language learners understand.

### Practical 36 — Make a small risk register

1. Create columns for asset, risk, likelihood (1–3), impact (1–3), control, owner and review date.
2. Add a fictional school email account as the first asset.
3. Enter a risk such as “someone reuses a password from another site.”
4. Choose likelihood and impact scores and multiply them to get a simple priority number.
5. Add controls such as unique passphrases, MFA and an account owner; set a review date.

**Check:** Learner can explain that scores help prioritize discussion and are not exact predictions.

### Practical 37 — Triage an alert like a SOC analyst

**Sample alert:** “Two failed logins for `student-demo`, then one success at 10:15 from the classroom computer.”

1. Create a ticket with a made-up ID and copy the alert exactly.
2. Write what happened, when, where and which account/device were involved.
3. List one normal explanation and one concerning explanation without deciding which is true.
4. Assign an initial priority and explain what would raise it, such as an unrecognized sign-in or access to sensitive records.
5. State the safe escalation: send the ticket to the authorized account owner/IT team and wait for instructions.

**Check:** Learner does not label the event an attack based on one clue alone.

### Practical 38 — Build a beginner cybersecurity portfolio page

1. Open a word processor or a new local document.
2. Add your name (or a class alias), the course skills practised and tools used.
3. Include one sanitized sample: a network diagram, a fictional risk register or an incident report with all personal details removed.
4. Add a short explanation of what you did, what you learned and what you would improve.
5. Save locally as `Cybersecurity-Portfolio-Practice`. Do not publish account details, internal school information, real logs or confidential findings.

**Check:** Portfolio shows clear communication and responsible handling of information.

## Day 18 — Integrated cybersecurity capstone

### Lecture notes

#### Capstone briefing

Today you will act as a small security team responding to a fictional incident. There is very little new theory; instead you will use everything from the past six weeks together. Your case pack will contain a suspicious email, a short login log, a packet capture or summary, an endpoint alert and an asset list. Real incidents arrive like this: scattered clues from different sources, some important and some not.

Approach the case the way a professional would. Start by reading everything once without drawing conclusions. Then build a **timeline**, placing each event in time order and noting its source. Keep two columns: **facts**, which you can point to in the evidence, and **assumptions or questions**, which still need checking. Give each piece of evidence an ID, describe it neutrally and, where you have a file, record its hash. Identify which assets are affected and which part of the CIA triad is at risk. Use the incident response stages to decide what the authorised IT owner should do immediately, what should happen during recovery and what controls would prevent it from happening again.

When you present, remember that your audience may not be technical. Lead with the issue and the impact, support each point with evidence, be honest about what is still uncertain and finish with clear recommendations and owners. Five confident, well-supported minutes are better than twenty minutes of tool output. The trainer will assess not only whether you found the important clues but whether you handled evidence carefully, stayed within safe boundaries and communicated clearly. This is exactly what employers look for in a beginner security professional.

Day 18 follows the **capstone day timetable**. The capstone investigation is the Week 6 end-of-week practical lab.

## Week 6 Practical Lab — Integrated capstone investigation (Practicals 39–40)

### Practical 39 — Capstone team investigation (9:15 – 10:45)

**Trainer prepares:** a fictional case pack with a suspicious-email screenshot, a short login log, a sanitized packet capture or summary, a basic endpoint alert and a pretend asset list. Do not use live attacks or real account data.

1. Assign team roles: coordinator, evidence recorder, risk reviewer and presenter. Small teams may combine roles.
2. Read the case pack and create a timeline. Record facts separately from assumptions.
3. Identify affected assets, possible risks and the evidence that supports each concern. Log each item in an evidence table with an ID and hash where possible.
4. Recommend immediate safe actions for the authorized IT owner, followed by recovery and prevention steps.
5. Prepare a one-page incident summary with issue, evidence, impact, action, owner and next step.

**Check:** Every recommendation is linked to a fact or clearly marked as something to verify.

### Practical 40 — Present and review the capstone (11:00 – 12:15)

1. Present the team's one-page summary in five minutes using plain language.
2. Explain one key finding, what evidence supports it and one thing that remains uncertain.
3. Give two prioritized recommendations and identify who should own each action.
4. Answer questions without sharing secrets or claiming more than the evidence shows.
5. Complete an individual reflection: one skill learned, one safety rule remembered and one topic to keep practising.

**Check:** The presentation is clear, evidence-based and understandable to a non-technical listener.

## Week 6 Quiz (12:15 – 12:35)

1. What does a chain-of-custody record show?
   A. The password of the evidence owner  B. Who handled the evidence, when, where and why  C. Who is guilty  D. How fast the computer is
2. Why should investigators work on an authorized copy instead of the original evidence?
   A. Copies are always smaller  B. To keep the original unchanged and reliable  C. Originals cannot be opened  D. It is faster to delete copies
3. In a risk register, a risk has likelihood 2 and impact 3. What is its simple priority score?
   A. 5  B. 1  C. 6  D. 23
4. What is the difference between a policy and a procedure?
   A. A policy explains expected rules; a procedure gives the steps  B. They are the same thing  C. A procedure is only for managers  D. A policy is a list of passwords
5. Which set of items should a useful incident summary include?
   A. Rumours, guesses and blame  B. Issue, evidence, impact, action, owner and next step  C. Only the technical tool output  D. Every password involved

## Week 6 Assignment — Final cybersecurity portfolio

**Due:** one week after Day 18. Submit a single document saved on your own device or printed. Remove all real personal details.

1. **Portfolio:** improve your Practical 38 portfolio page and add three sanitized samples from the course (for example the Week 3 network design, the Week 4 finding report and the Week 5 incident record).
2. **Capstone write-up:** write a one-page individual version of your team's capstone summary, including what you would do differently.
3. **Policy and risk:** attach your acceptable-use rule (Practical 35) and risk register (Practical 36) with at least three risks.
4. **Career plan (150–200 words):** choose one beginner cybersecurity role, list two skills from this course that prepare you for it and two skills you will practise next.

**Marking (20 points):** portfolio samples 6 • capstone write-up 5 • policy and risk register 5 • career plan 4.

---

# Instructor Wrap-Up

## End-of-course learner checklist

- [ ] I can explain assets, threats, vulnerabilities, risks and controls.
- [ ] I can use basic computer and network information screens safely.
- [ ] I can explain passwords, MFA, least privilege and updates.
- [ ] I can recognize common phishing warning signs and report them safely.
- [ ] I understand that security testing needs clear permission and scope.
- [ ] I can describe what a log, alert, hash and incident record are for.
- [ ] I can recommend a practical control and explain it in plain language.
- [ ] I know when to stop and ask the responsible trainer or IT person.

## Simple assessment guide

For each practical, assess whether the learner followed the steps safely, recorded what they observed, distinguished facts from assumptions and could explain the result in their own words. Reward careful reporting and safe decisions, not just fast tool use.

### Suggested course weighting

| Component | How many | Weight |
|---|---|---|
| Daily practicals (completed safely, checks met) | 40 | 20% |
| End-of-week practical labs | 6 (Lab 6 = capstone) | 20% |
| Weekly quizzes (5 questions each) | 6 × 5 = 30 questions | 15% |
| Weekly assignments (Weeks 1–5) | 5 × 10 points | 25% |
| Final portfolio (Assignment 6) and capstone presentation | 1 | 20% |

A learner who completes all labs, scores at least 60% across the quizzes and submits all assignments can be considered to have completed the course.

## Quiz answer key (trainer only)

Remove this section before printing learner handouts.

| Quiz | Q1 | Q2 | Q3 | Q4 | Q5 |
|---|---|---|---|---|---|
| Week 1 | B | C | B | C | B |
| Week 2 | C | B | B | C | C |
| Week 3 | B | B | C | B | B |
| Week 4 | B | C | B | C | C |
| Week 5 | B | B | C | B | C |
| Week 6 | B | B | C | A | B |

**Explanations to read out after each quiz:**

- **Week 1:** Confidentiality = right people only; a weak password is a weakness (vulnerability); DNS turns names into addresses; `pwd` prints the working directory; `127.0.0.1` is your own computer.
- **Week 2:** Always verify through a separate known channel; MFA needs two *different* factor types; least privilege = only what the role needs; report warnings, never disable protections; authorization decides what an identified, authenticated user may do.
- **Week 3:** Segmentation keeps guests away from staff devices; a VPN encrypts the connection but does not make you anonymous or safe; `dns` shows name lookups; HTTPS protects data in transit, not honesty; permission and scope come first.
- **Week 4:** Find → validate → prioritize → remediate → verify; severity is technical, risk depends on context; broken access control = reaching what you should not; hashing = fingerprint; encoding is not secrecy.
- **Week 5:** Share only with named people; report unknown forwarding rules through official channels; logs show events, not causes; prepare → detect/analyze → contain → eradicate → recover → learn; stop, note, report.
- **Week 6:** Chain of custody tracks handling; copies protect the original; 2 × 3 = 6; policy = rules, procedure = steps; issue, evidence, impact, action, owner, next step.

## Closing message for learners

Good cybersecurity starts with curiosity and care: understand what you are protecting, get permission, observe carefully, preserve evidence, and explain what you found clearly.
