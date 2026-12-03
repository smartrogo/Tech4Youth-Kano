# Cybersecurity Training
## Week 1 of 6 — Lecture Notes and Step-by-Step Practicals

**Six-week programme | 3 training days this week (Days 1–3) | 4 hours per day, 9:00 AM – 1:00 PM | 12 contact hours**

This handbook contains the full lecture notes for each day, written as continuous teaching text rather than slide bullets, so the trainer can teach from it directly and learners can read it before or after class. Each day's lecture is followed by the live scenario and the step-by-step practicals. Day 3 of the week ends with the weekly practical lab, a 5-question quiz and the weekly assignment. Work only on your own device, a device you have permission to use, or an instructor-provided lab. Never test public systems or other people's accounts. Do not share passwords or MFA codes.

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

## Week 1 quiz answer key (trainer only)

Remove this section before printing learner handouts.

| Quiz | Q1 | Q2 | Q3 | Q4 | Q5 |
|---|---|---|---|---|---|
| Week 1 | B | C | B | C | B |

- **Week 1:** Confidentiality = right people only; a weak password is a weakness (vulnerability); DNS turns names into addresses; `pwd` prints the working directory; `127.0.0.1` is your own computer.
