# phishing-email-investigation-

Phishing Email Investigation Report
Subject: "Attention Dear Beneficiary" | File: First_Email.eml | Date: December 6, 2023
1. Summary
This technical investigation confirms with high confidence that the inbound message bearing the subject "Attention Dear Beneficiary" is a malicious phishing communication operating as an advance-fee (419) scam. A disciplined, 7-step email header and content analysis identified severe indicators of compromise across every layer of the message artifact:

•	Identity Impersonation & Lures: Clear discrepancy between the display name ("Mrs Janet Yellen"), Canadian telecom domain (@sasktel.net), and consumer webmail reply targets (agentcynthiajamescontact01@gmail.com and usanewjamesfingerprint@gmail.com).
•	Unrelated & Flagged Infrastructure: Originating server mail.yobow.cn (183.56.179.169) holds no authorization for the sender domain, was flagged as Suspicious on VirusTotal by LevelBlue, and carries an extensive record of reports on AbuseIPDB for email spam, phishing, and proxy abuse.
•	Complete Authentication Failure: Evaluated as spf=softfail, dkim=none, dmarc=none, and composite authentication failure (compauth=fail reason=001).
•	Fraudulent Body Content: Fabricated claims of $16,000,000.00 USD in COVID-19 relief funds packaged in luggage via Wells Fargo Bank, employing diplomatic delivery decoys.


2. Findings (Step-by-Step Analysis)
   
Step 1: From vs. Reply-To Mismatch
•	From Address: "Mrs Janet Yellen" <p.chambers@sasktel.net> — Demonstrates direct display name impersonation. The envelope domain (@sasktel.net) corresponds to a regional Canadian telecommunications provider, bearing no organizational alignment with the identity referenced in the display name.
•	Reply-To Address: agentcynthiajamescontact01@gmail.com — Header redirection configured to route all victim replies away from the sending mailbox and directly to a free, unmonitored consumer webmail account.
•	Assessment: A direct, irreconcilable divergence exists between the purported public official identity in the display name, the Canadian telecom sender envelope (@sasktel.net), and the free consumer webmail Reply-To target, confirming identity spoofing and social engineering lure tactics.

Step 2: Nearest Received Header Analysis
•	Earliest Inbound Relay: Internal message injection header indicates submission from User (localhost [127.0.0.1]) by mail.yobow.cn (Postfix) with SMTP ID 6414E20EB5FD.
•	External Gateway Transfer: Handed off from originating host mail.yobow.cn (183.56.179.169) directly to perimeter filter DM6NAM04FT068.mail.protection.outlook.com.
•	Assessment: The physical sending infrastructure domain (mail.yobow.cn) is entirely unassociated with the sender domain (sasktel.net), establishing that the email was injected via an alien external host.

<img width="1630" height="776" alt="Screenshot 2026-12-27 114635" src="https://github.com/user-attachments/assets/4204abb1-24fc-467a-bdc6-8365a8bdca84" />

Step 3: VirusTotal Domain Reputation Check (mail.yobow.cn)
•	Detection Score: 0/92 security vendors classified the domain as malicious on public feeds.
•	Notable Threat Vendor Flag: While most visible engines returned a clean status, LevelBlue flagged mail.yobow.cn as Suspicious, underscoring suspicious behavioral history.

<img width="1592" height="802" alt="Screenshot 2026-12-27 120945" src="https://github.com/user-attachments/assets/83336335-fbf5-4437-87aa-bc137a3d9d7d" />

Step 4: Authentication Check — SPF SoftFail
•	Received-SPF Evaluation: SoftFail (protection.outlook.com: domain of transitioning sasktel.net discourages use of 183.56.179.169 as permitted sender).
•	Authentication-Results Evaluation: Explicitly confirms spf=softfail (sender IP is 183.56.179.169) smtp.mailfrom=sasktel.net.
•	Assessment: The DNS TXT SPF record published by sasktel.net does not authorize IP 183.56.179.169 to emit communications under its domain namespace.
Step 5: Sender IP Reputation Check (183.56.179.169) — VirusTotal & AbuseIPDB
•	Network Ownership: Originating IP 183.56.179.169 is registered under CHINANET infrastructure.
•	AbuseIPDB Profile: Documented with 9 abuse reports across 8 distinct reporting entities, dating back to initial logging on November 9, 2023.
•	Abuse Categorization: Highly concentrated in Email Spam, Phishing, Open Proxy, Exploited Host, Spoofing, Hacking, and Brute-Force.
•	Notable Threat Intel Analyst Reports: Explicit entries highlight "Nigerian 419 Phishing Email Spam", "Email Subject: Thank you for helping out", "E-Mail SPAM - Cannot find your hostname", and notifications indicating "183.56.179.169 has been banned for [spam]".

<img width="1526" height="781" alt="Screenshot 2026-12-27 122516" src="https://github.com/user-attachments/assets/e8828281-30aa-41ca-8f29-0121dcb67a26" />


Step 6: Additional Authentication Checks — DKIM & DMARC
•	DKIM Verification: dkim=none (message not signed) — Confirms no cryptographic digital signature was affixed to prove message integrity or authenticity.
•	DMARC Policy Check: dmarc=none action=none header.from=sasktel.net — No operational enforcement policy was established to govern spoofed header alignment.
•	Composite Authentication Verdict: Resulted in compauth=fail reason=001, demonstrating that inbound Microsoft defense engines detected explicit sender spoofing
Step 7: Main Message Body Analysis
•	MIME & Charset Headers: Content-Type: text/html; charset="Windows-1251" with Content-Transfer-Encoding: 7bit. Usage of the Cyrillic character set is typical of automated mass-mailing templates and spam generation toolkits.
•	Fabricated Authority Entities: Asserts correspondence from "United States Funds Authority", "USA Funds P.O. Box 6028, Indianapolis", "Finance Director: Janet Yellen", and "Head Office Brooklyn, New York, United States", while providing another external free webmail contact: usanewjamesfingerprint@gmail.com.
•	Social Engineering Lure: Informs the recipient that their email address is among 15 selected beneficiaries to receive overdue "(COVID-19) funds" valuing $16,000,000.00 (Sixteen Millions USD) secured inside consignment luggage by "Wells Fargo Bank United States", with a PIN code release scheduled post-confirmation.
•	Delivery Option Trap: Requests selection between two "diplomatic agents" for in-person parcel delivery, spotlighting "1. Diplomatic Agent Miss. Cynthia R. James" (Direct email: agentcynthiajamescontact01@gmail.com).
•	 Assessment: Textbook 419 advance-fee fraud displaying poor grammatical mechanics, astronomical financial promises, institutional impersonation, and fraudulent diversion into unmonitored consumer webmail mailboxes.

<img width="1531" height="795" alt="Screenshot 2026-12-27 123208" src="https://github.com/user-attachments/assets/51909292-c53d-46a8-a475-c08c00949b02" />

 
3. Conclusion
Synthesis of all 7 analysis stages definitively proves that the investigated email is a confirmed advance-fee (419) phishing scam. The threat actor orchestrated high-profile display name impersonation ("Janet Yellen") over a spoofed legitimate telecom domain (sasktel.net), routed traffic through an anomalous origin server (mail.yobow.cn / 183.56.179.169) carrying a Suspicious VirusTotal rating and prior AbuseIPDB phishing reports, and failed every authentication verification standard (SPF SoftFail, DKIM=none, DMARC=none, compauth=fail). The fraudulent $16 million COVID-19 luggage lure serves purely to divert recipient communication to attacker-controlled Gmail addresses (agentcynthiajamescontact01@gmail.com and usanewjamesfingerprint@gmail.com).
Given the unambiguous indicators of fraudulent intent and transport spoofing, this incident is categorized as a malicious phishing attempt requiring immediate technical remediation.

4. Steps (Recommended Actions & Remediation)
•	Quarantine & Block Indicators:
o	Block malicious infrastructure: Blacklist IP 183.56.179.169 and host domain mail.yobow.cn across firewall and SEG rules, confirming threat intel correlation prior to broad blocking to prevent collateral disruption.
o	Block recipient drop mailboxes: Create transport and SOAR rules to drop all traffic referencing agentcynthiajamescontact01@gmail.com and usanewjamesfingerprint@gmail.com.
o	Purge tenant instances: Execute administrative search-and-purge procedures across Microsoft Purview to hard-delete any matching message copies across all mailboxes.
o	Audit email and gateway egress telemetry for outbound messages directed to agentcynthiajamescontact01@gmail.com or usanewjamesfingerprint@gmail.com.
o	If user interaction is identified, isolate the endpoint, force a credential reset, and audit for secondary data exposure or fraudulent financial commitment.
•	Check for User Interaction:
o	Query email transport, SIEM, DNS, and proxy egress logs to determine if any internal users replied to agentcynthiajamescontact01@gmail.com or followed links associated with this infrastructure.
o	If user interaction is verified, initiate standard credential compromise and secondary payload inspection protocols for the affected account.
•	Preserve Forensic Evidence:
o	Store the pristine, raw First_Email.eml artifact securely within cold incident repository storage.
o	Calculate and document the SHA-256 cryptographic hash of the artifact to preserve chain of custody integrity for compliance and legal records.
•	Awareness & Ongoing Monitoring:
o	Issue user security awareness reminders highlighting sender verification techniques, focusing on checking the actual SMTP address rather than display names.
o	Deploy targeted SIEM detection alerts for advance-fee keywords, COVID-19 relief funds, and unauthorized impersonation of "Janet Yellen" or "Wells Fargo".

