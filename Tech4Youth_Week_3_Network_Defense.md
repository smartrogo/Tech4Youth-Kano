# Cybersecurity Training
## Week 3 of 6 — Lecture Notes and Step-by-Step Practicals

**Six-week programme | 3 training days this week (Days 7–9) | 4 hours per day, 9:00 AM – 1:00 PM | 12 contact hours**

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

## Week 3 quiz answer key (trainer only)

Remove this section before printing learner handouts.

| Quiz | Q1 | Q2 | Q3 | Q4 | Q5 |
|---|---|---|---|---|---|
| Week 3 | B | B | C | B | B |

- **Week 3:** Segmentation keeps guests away from staff devices; a VPN encrypts the connection but does not make you anonymous or safe; `dns` shows name lookups; HTTPS protects data in transit, not honesty; permission and scope come first.
