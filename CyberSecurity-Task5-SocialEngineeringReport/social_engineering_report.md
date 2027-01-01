# Social Engineering Attacks — Research Report
**Intern:** Phineas Sithole | **Track:** Security Analyst | **Task:** 5

## 1. Introduction

Social engineering refers to a collection of tactics employed by attackers to deceive people to bypass security measures, such as providing login information, opening malicious attachments, or authorizing fraudulent transfers (Cybersecurity and Infrastructure Security Agency [CISA], n.d.). Such attacks don't target software weaknesses but turn on common human behaviors, such as trust, urgency, deferring to authority, and curiosity.

It is still one of the most useful attack vectors, as firewalls, filters and endpoint products are incapable of blocking an authorized employee that wishes to complete a request that is harmful. According to Verizon's 2026 Data Breach Investigations Report (DBIR), which includes more than 22,000 confirmed data breaches, the “human element” was a factor in 62% of the breaches, and “social engineering” resulted in 16% of the breaches, with 41% of that social engineering done via non-email methods (Verizon, 2026). Mobile and Live channels are also highly risky, as phishing volume rose to 1,069,681 reported attacks in Q2 2026 (Anti-Phishing Working Group [APWG], 2026) and business email compromise losses reached approximately $3.05 billion in 2025 (Federal Bureau of Investigation [FBI], 2026) according to the FBI IC3 reporting in 2026 industry roundups (Anti-Phishing Working Group [APWG], 2026; Federal Bureau of Investigation [FBI], 2026).

Attackers favor social engineering because crafting a convincing psychological lure is often faster and more reliable than finding and chaining together technical exploits. They can seamlessly pivot across email, voice calls, SMS, and messaging apps to find the channel where a victim is most vulnerable. While security awareness training helps, it is not a magic bullet: KnowBe4 (2026) reports that average click rates on simulated phishing engagements dropped from 33.2% before training to 4.2% after one year of continuous simulations. However, users still fall for lures that incorporate live pressure tactics or synthetic media, proving that human vigilance must be supported by layered technical and procedural controls (KnowBe4, 2026; Verizon, 2026).

## 2. Phishing

Phishing includes social engineering messaging that attempts to deceive users—usually masquerading as a trusted institution, employee or service—to disclose credentials, install malware or send money. Bulk phishing attacks are the traditional ones that hit a broad range of users, whereas today's attacks often are more refined to target a particular job function or medium. Spear phishing uses information that's been gathered about a specific individual or organization, making the message appear relevant. Spear phishing that targets executives or board members, usually disguised as legal notices, tax filing or a wire request, is whaling. Vishing (voice phishing) takes the trick off the internet and onto the telephone line, while smishing (Short Message Service [SMS] phishing) sends messages, often disguised as delivery service, financial institution or Information Technology (IT) helpdesk, that lead victims to credential-harvesting URLs.

Typically, in a phishing attack, there is a brief iterative process of reconnaissance, lure construction, delivery, engagement, and follow-up. Attackers collect information about public profiles and/or leak accounts, create a fake login screen or malicious attachment, and send it during busy periods and skim. After the user enters a password or opens a macro-enabled file, the attacker captures the session (and may also relay multi-factor authentication (MFA) challenges in real-time) or drops a loader, which then allows them to gain a deeper foothold in the network.

A real-world example not suggested by the task card can be seen in the 2016 spear phishing attack on John Podesta and associated accounts of the Democratic National Committee (DNC) using a legitimate looking credential harvesting message that pretended to be a security alert. Instead of taking advantage of a software glitch, the attackers instead steered the victim to a phony logon screen to obtain account info that would then allow access to sensitive public correspondence and fallout throughout the election cycle.

### Four Prevention Recommendations

**1. Use phishing-resistant multi-factor authentication (MFA) for all accounts**, including hardware security keys or passkeys, which are more difficult to be stolen and relayed.
Never do this in-band: 

**2. Check sender identity and domains out of band: Check full headers,** lookalike domains and confirm unexpected payment, payroll or IT requests using known internal phone number or directory.

**3. Strengthen email and messaging security:**
Ensure that users are not reaching credential pages due to unchecked links, apply Sender Policy Framework (SPF), Domain Based Message Authentication Reporting and Conformance (DMARC), and DomainKeys Identified Mail (DKIM) authentication, and default to blocking risky attachment types.

**4. Conduct practical, “blameless” reporting drills:**
Foster a culture of reporting suspicious emails, texts, and calls and incentivize timely reporting for security teams to be able to block active infrastructure early.


## 3. Pretexting

Pretexting is a social engineering technique that involves building a plausible story, or pretext, to gain the trust of the target person to obtain sensitive information or carry out an unauthorized activity (Cybersecurity and Infrastructure Security Agency [CISA], n.d.). Pretexting is a type of phishing that takes time to prepare the victim, using a realistic back-and-forth conversation via phone, email or chat, often pretending to be a vendor, finance or Information Technology (IT) department or Human Resources (HR).

They do this by combining open-source information (such as organizational charts, job postings, and stack clues from public profiles) and an authentic-looking operating cover story like a multi-factor authentication (MFA) reset or an imminent update to the account.

### Real-World Case Study: The 2023 MGM Resorts Attack

One of the recent real-world incidents is the September 2023 attack on MGM Resorts International (Metro-Goldwyn-Mayer) which was attributed in the public record to the Scattered Spider threat group that was associated with the ALPHV/BlackCat ransomware operation. Instead of exploiting a zero day software vulnerability, attackers allegedly dug up the employee's public profile on LinkedIn and called the IT help desk of MGM, which they pretended to be. The callers then provided the collected data to help-desk staff during a short conversation, convincing them to change the account's password and MFA settings, which enabled them to obtain valid access to MGM's cloud environment and Okta identity platform.

Upon infiltration, the attackers rapidly gained privileges, stole personal customer information, and spread ransomware throughout MGM's network.The ransomware encrypted much of the environment, MGM refused to pay the ransom for the intrusion that caused the disruption of its slot machines, digital room keys, reservation platform, and mobile services at its properties for about ten days. In its October 5, 2023 filing of Form 8-K with the U.S. Securities and Exchange Commission (SEC), MGM provided an estimate of $100 million negative impact to Adjusted Property earnings before interest, taxes, depreciation, amortization, and restructuring or rent costs (EBITDAR), along with less than $10 million in one-time expenses related to the response.

### Three Prevention Measures

**1. Out of band identity verification:**
Ensure that the help desk, Human Resources (HR), and finance teams verify the identity of callers by using an official directory callback or live verification before resetting MFA or changing payment information (National Institute of Standards and Technology [NIST], n.d.).

**2. "Don't give public operational clues" (CISA, n.d.):**
Train staff to avoid sharing with public profile internal tooling, badge photos or reporting lines.

**3. Establish clear pause-and-escalate authority:**
Provide employees with explicit permission to stop unusual requests and escalate them another way (SANS Institute, n.d.).

## 4. Baiting

Baiting is a type of social engineering technique that tricks the victim by promising something valuable (free tool, bonus, or interesting file), forcing the victim to install malware or reveal information (CyberX World, 2026; IT GOAT, 2026). Physical baiting consists of tangible items such as USB flash drives, conference swag or charging cords left in places where employees are likely to find them, digital baiting involves fake software installers, pirated media, or confusing pop up messages, and hybrid baiting combines both tactics, for example a QR (Quick Response) code on a flyer directing to a malicious website (CyberX World, 2026; IT GOAT, 2026).

Real-World Case Study: Stuxnet and Removable-Media Propagation

The Stuxnet worm from 2010 is a real-life example of a removable media attack, in which the attacker made use of a physical transfer mechanism to communicate between isolated environments where network defenses were unable to reach (Center for Security Studies [CSS], 2017; Shieldworkz, 2026). Instead of exploiting the Internet, attackers exploited Windows vulnerabilities on systems associated with Iran's Natanz enrichment facility using infected USB drives placed via contractor and supply-chain contact points to target Siemens Programmable Logic Controllers (PLCs) that were controlling centrifuge motors (CSS, 2017; Shieldworkz, 2026).

It demonstrated the severe physical and operational impact of a seemingly innocuous storage device – this reportedly caused damage to approximately 1000 centrifuges while concealing abnormal conditions from operators – and illustrated the need to continue to have effective air-gapped networks despite the absence of human handling of removable media (CSS, 2017; Shieldworkz, 2026; TYREX, n.d.).

### Three Prevention Measures

**1. Restrict removable media and autorun:**
Disable autorun and route any drives found to security rather than personal or work machines (CyberX World, 2026; IT GOAT, 2026).

**2. Approved software channels:**
If staff need to download software, applications, updates, and drivers are required through approved enterprise software repositories, not from third-party software installers or promotional links (IT GOAT, 2026).

**3. Conduct practical awareness exercises**
Use conference swag, QR codes, and “too good to be true” enticements, to encourage automatic reporting of found media (CyberX World, 2026; National Institute of Standards and Technology [NIST], n.d.).

## 5. Quid Pro Quo

Quid pro quo is a Latin phrase that means "something for something". Within the context of social engineering, it is a strategy in which a potential attacker provides an advantage, service or “fix” for sensitive data, access or credentials. 

While quid pro quo is typically a one-time exchange, pretexting tends to be a long-term fabricated situation. One of the classic examples is when an attacker pretends to be from IT support. The attacker could dial multiple extensions in an organization pretending to be a member of the internal help desk. Eventually, they end up with an employee that has a small technical problem. The attacker then promises to "fix the problem" at that very moment, but asks the employee to temporarily disable the security software or give their username and password to the "technician" so the "technician" can "install the patch".

### Prevention Measures
These are some of the strategies organizations can take to defend themselves against quid pro quo attacks:

**1. Verify Inbound IT Requests:**
Set a policy that no employee should ever be contacted by the IT department without verification of an IT request. When an employee receives a call from someone claiming to be a tech support specialist they should hang up and call the official IT helpdesk phone number to confirm.

**2. Never share credentials:**
Employees should be instructed not to give their passwords or multi-factor authentication (MFA) codes, even when being requested by someone they know on the telephone, email or chat.

**3. Log and monitor helpdesk communication (in and out):**
Security can easily trace the call number if an employee calls in a strange call and alert other employees.

## 6. Comparison Table
| Attack Type | Primary Target | Psychological Lever Exploited | Best Countermeasure |
|---|---|---|---|
| Phishing | An attack targeting a large base of users or specific executives (Whaling attack). | Urgency, fear, curiosity, or trust in a known brand. | Phishing-resistant MFA, email authentication (SPF/DKIM/DMARC) and regular training. |
| Pretexting | Helpdesk staff, HR or Finance departments. | Empathy, helpfulness, deference to authority or fear of getting in trouble. | Strict out-of-band identity verification (callback policies) and Zero Trust access. |
| Baiting | Curious employees or those seeking free software. | Greed, curiosity or the need to get a quick reward. | Disabling AutoRun on endpoints, blocking unauthorized USB ports, and using approved software repositories. |
| Quid Pro Quo | Employees with minor technical problems. | Reciprocity (wanting the other person "to help" you) and gratitude for "help". | Strict IT policies (eg "IT does not ask for passwords") and logging or monitoring helpdesk calls. |

## 7. Organisational Recommendations

Organizations need to get beyond an annual compliance video, and establish a continuous, up-to-date, and effective security awareness program, to create a resilient human firewall. The following is a 5-point checklist for the essential elements of an effective employee training strategy:

**1. Educate and Train Staff on Identifying and Reporting of Social Engineering:** (e.g., Phishing, Pretexting, Baiting – Urgent Language, Unexpected Attachments, Credential Requests).
Have a clear and blame-free procedure for reporting suspicious emails or calls to the security team ASAP.

**2. Apply Good Password Practices and MFA:** 
Train staff about the importance of using complex and unique passwords, and Multi-Factor Authentication (MFA). Remind them that IT will NEVER ask them for their password or MFA codes via phone, text or email.

**3. Secure physical and digital environments:**
Train staff on the risks associated with physical baiting such as plugging into found USB drives, and using insecure public Wi-Fi for work. 

**4. Practice safe data handling:**
Train staff on identifying sensitive data and the approved methods of handling the data both internally and externally. This encompasses checking recipient e-mail addresses prior to sending private info, plus encrypted channels when needed.

**5. Familiarize all employees with Incident Response Procedures:** 
Make sure everyone understands their actions in the event they think they have clicked on a malicious link or that their credentials have been compromised. The process must be straightforward: disconnect from network, report to IT right away and don't try to repair themselves.

## 8. References

Anti-Phishing Working Group. (2026). *Phishing activity trends report: 2nd quarter 2026*. APWG. 

Center for Security Studies. (2017). *Hotspot analysis: Stuxnet* (CSS Cyber Defense Project). ETH Zurich. https://css.ethz.ch/content/dam/ethz/special-interest/gess/cis/center-for-securities-studies/pdfs/Cyber-Reports-2017-04.pdf

Cybersecurity and Infrastructure Security Agency. (2021, February 1). *Avoiding social engineering and phishing attacks*. https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks

CyberX World. (2026). *Baiting attack: Definition, examples, and prevention*. CyberX. 

Federal Bureau of Investigation. (2018, July 13). *Indictment: United States v. Viktor Borisovich Netyksho et al.* U.S. Department of Justice. https://www.justice.gov

Federal Bureau of Investigation. (2026). *Internet crime report 2025*. FBI Internet Crime Complaint Center (IC3). 

IT GOAT. (2026). *Social engineering attacks: Types, examples, and prevention*. IT GOAT. 

KnowBe4. (2026). *2026 phishing by the numbers benchmark report*. KnowBe4. 

National Institute of Standards and Technology. (n.d.). *Small business cybersecurity case study series*. https://www.nist.gov

SANS Institute. (n.d.). *SANS InfoSec Reading Room: Social engineering*. https://www.sans.org/reading-room/

Securities and Exchange Commission. (2023, October 5). *Form 8-K: MGM Resorts International cybersecurity incident disclosure*. https://www.sec.gov

Shieldworkz. (2026). *Stuxnet: The cyber weapon that changed the world*. Shieldworkz. 

TYREX. (n.d.). *The impact of Stuxnet on industrial control systems*. TYREX Cybersecurity. 

Verizon. (2026). *2026 data breach investigations report*. https://www.verizon.com/business/resources/T343/reports/2026-dbir-data-breach-investigations-report.pdf
