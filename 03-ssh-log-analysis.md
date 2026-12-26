# Case Study: SSH Login Analysis in Splunk

**Objective:** Find suspicious login activity in a log.

**Evidence:** ssh_practice.log, 4 sample events that I created
for practice (not from a real system).

**Tool:** Splunk Enterprise on Kali Linux

## Findings
- All 4 events came from 192.0.2.10.
- Three failed logins (admin twice, root once) between 10:01:11
  and 10:01:19.
- A successful login for admin followed at 10:01:30.

## Conclusion
Repeated failures followed by a success can indicate password
guessing. In a real case I would check what the account did
after logging in, and escalate.

## Limitations
A very small, made-up log. It does not prove an attack.

## Screenshots
![Count by source IP](splunk-ip.png)
![Login results](splunk-logins.png)
