# Cybersecurity Training
## Week 4 of 6 — Lecture Notes and Step-by-Step Practicals

**Six-week programme | 3 training days this week (Days 10–12) | 4 hours per day, 9:00 AM – 1:00 PM | 12 contact hours**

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

## Week 4 quiz answer key (trainer only)

Remove this section before printing learner handouts.

| Quiz | Q1 | Q2 | Q3 | Q4 | Q5 |
|---|---|---|---|---|---|
| Week 4 | B | C | B | C | C |

- **Week 4:** Find → validate → prioritize → remediate → verify; severity is technical, risk depends on context; broken access control = reaching what you should not; hashing = fingerprint; encoding is not secrecy.
