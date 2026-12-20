# Job Applications, Interviews, and the STAR Method

## 1. Preparing to apply

When targeting entry-level roles (SOC Analyst Tier 1, IT Security Analyst, Junior InfoSec Analyst, or IT Support transitioning to security):

- Tailor the resume summary and skills order to each job posting.
- Keep cover letters short: state the role, connect one or two relevant coursework projects or CS skills, and explain why you want to work on their team.
- Prepare a 30–45 second **elevator pitch** covering your background, what you have been practicing, and the type of entry-level role you are pursuing.

## 2. Common interview stages

1. **Phone/recruiter screen:** Basic fit, availability, communication, and interest in the role.
2. **Hiring manager / behavioral interview:** Past teamwork, problem-solving, learning habits, and how you handle pressure or mistakes.
3. **Technical interview:** Networking basics (ports, TCP/IP, DNS), phishing checks, CIA triad, Linux commands, SQL filtering, or walking through how you would triage an alert.

## 3. Activity: Using the STAR method

The **STAR method** keeps behavioral answers structured and concrete:

- **S — Situation:** Brief context for what was happening.
- **T — Task:** What you needed to figure out or deliver.
- **A — Action:** The specific steps *you* took.
- **R — Result:** What happened and what you learned.

### Worked example 1 — Handling a simulated alert triage exercise
- **Situation:** During my incident documentation exercise, a simulated SIEM alert flagged an executable download followed by PowerShell running from Word on a finance workstation.
- **Task:** I needed to document the timeline, verify the suspicious indicators, and recommend containment steps clearly enough for a Tier 2 handoff.
- **Action:** I mapped the sequence across proxy, DNS, firewall, and EDR logs, separated confirmed observations from follow-up checks, checked file hash reputation guidance, and organized immediate isolation and recovery actions in an Incident Handler's Journal.
- **Result:** The finished write-up gave a clear chronological record linking initial access to containment and post-incident hardening suggestions, which taught me to check multiple log sources before drawing conclusions.

### Worked example 2 — Debugging a Python automation script
- **Situation:** While building a Python script to remove revoked IP addresses from an allow list file, testing showed it risked raising a `ValueError` if an IP in the removal list was missing from the file.
- **Task:** Make the update logic reliable without overwriting the file with bad data.
- **Action:** I split the file text into a list, added a membership check (`if element in ip_addresses:`) before calling `.remove()`, and tested it on sample documentation IPs including an entry not present in the original list.
- **Result:** The script ran cleanly, removed only matching entries, and saved a properly formatted allow list file.

*(Both examples are drawn from coursework/simulated exercises rather than a live corporate incident.)*

## 4. Good questions to ask interviewers

- What does a typical shift look like for a Tier 1 analyst on this team?
- Which SIEM, EDR, or ticketing tools would I use most in the first 90 days?
- How does the team handle escalation and handoffs between Tier 1 and Tier 2?
- How is success measured in the first six months?

## 5. Remote interview and confidence tips

- Test microphone, camera, lighting, and internet before the call, and keep a copy of your resume and notes nearby.
- If you do not know a technical answer, say so calmly and explain how you would look it up or verify it instead of guessing.
- Treat imposter syndrome as normal when starting out—entry-level interviews look for solid fundamentals, curiosity, and honest troubleshooting habits.
