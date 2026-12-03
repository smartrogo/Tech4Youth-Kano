# Cybersecurity Training
## Week 6 of 6 — Lecture Notes and Step-by-Step Practicals

**Six-week programme | 3 training days this week (Days 16–18) | 4 hours per day, 9:00 AM – 1:00 PM | 12 contact hours**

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

## Week 6 quiz answer key (trainer only)

Remove this section before printing learner handouts.

| Quiz | Q1 | Q2 | Q3 | Q4 | Q5 |
|---|---|---|---|---|---|
| Week 6 | B | B | C | A | B |

- **Week 6:** Chain of custody tracks handling; copies protect the original; 2 × 3 = 6; policy = rules, procedure = steps; issue, evidence, impact, action, owner, next step.
