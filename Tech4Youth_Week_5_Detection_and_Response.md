# Cybersecurity Training
## Week 5 of 6 — Lecture Notes and Step-by-Step Practicals

**Six-week programme | 3 training days this week (Days 13–15) | 4 hours per day, 9:00 AM – 1:00 PM | 12 contact hours**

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

## Week 5 quiz answer key (trainer only)

Remove this section before printing learner handouts.

| Quiz | Q1 | Q2 | Q3 | Q4 | Q5 |
|---|---|---|---|---|---|
| Week 5 | B | B | C | B | C |

- **Week 5:** Share only with named people; report unknown forwarding rules through official channels; logs show events, not causes; prepare → detect/analyze → contain → eradicate → recover → learn; stop, note, report.
