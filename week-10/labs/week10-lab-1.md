# Week 10 — Lab 1: Investigate What Needs Protection

Learner: Aisha Shadrawy
Case: Cloud Heights Family Clinic — Risk & Threat Investigation
Scenario date: Friday 13 March 2026, 09:00 (clinic local time)
Report generated: 2026-12-14T01:57:25.245Z
Study mode: Guided (hints available)

Completion checklist: all required work for Lab 1 is present.

## Evidence added to my findings
- EV-REC-01 — Email received at the reception mailbox
- EV-REC-02 — Sender address comparison card
- EV-REC-03 — Reception desk log note
- EV-REC-OFF-01 — Records application account list
- EV-REC-OFF-02 — Records access log extract
- EV-REC-OFF-03 — Practice manager statement — leavers
- EV-WKS-01 — Update status report (IT contractor, 13 March 2026)
- EV-WKS-02 — IT contractor statement
- EV-WKS-03 — Desk photo — signed-in laptop
- EV-WEB-01 — Website certificate details (captured 13 March 2026)
- EV-WEB-02 — Renewal process note
- EV-WEB-03 — What the public website actually holds
- EV-BAK-01 — Backup job history
- EV-BAK-02 — Restore testing statement
- EV-BAK-03 — Backup drive photo

## My investigation notebook
Reception: The clinic receives suspicious emails requesting scheduling account credentials. The scheduling account only requires a password, which could make unauthorized access easier if credentials are stolen. There is no evidence confirming that anyone responded or provided their passwords

Records Office: 4 employees share the same login, and the password is written on a card in a drawer. The password is not changed when employees leave. Since everyone uses the same account, the clinic cannot determine who accessed specific patient records.

Staff Workspace: 2 laptops have not received security updates in 90 days leaving them potentially vulnerable to attacks. There was also an unattended laptop that was unlocked and signed into the patient records application. There is no evidence that either issue has resulted in an actual security breach.

Website Station: The website certificate expires in 7 days and no one is responsible for keeping track of its renewal. An expired certificate could cause browser warnings and discourage patients from visiting the website. However, the website does not contain patient records.

Backup Room: The last successful backup was 14 days ago, and the clinic has never tested whether its data can be restored. The backup drive remains connected to the workstation, making it vulnerable to damage or malware affecting the workstation.

## Risk scenarios

| ID | Asset | Evidence | Threat / event | Vulnerability | Consequence | CIA | Unknown / question |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SC-01 | Appointment scheduling account | EV\-REC\-01 \(Email received at the reception mailbox\); EV\-REC\-02 \(Sender address comparison card\); EV\-REC\-03 \(Reception desk log note\) | Someone could use a phishing email to obtain an employee's login credentials and gain unauthorized access to the appointment system | The scheduling account only requires a username and password. Staff receive suspicious emails regularly and delete them without a documented reporting process | Someone could change or cancel patient appointments, causing scheduling issues and delays in patient care | Integrity, Availability | It is unknown whether an employee clicked the link or provided their login credentials |
| SC-02 | Patient records application | EV\-REC\-OFF\-01 \(Records application account list\); EV\-REC\-OFF\-02 \(Records access log extract\); EV\-REC\-OFF\-03 \(Practice manager statement — leavers\) | A current or former employee  could use the shared login to access patient records without authorization | Four employees share the same login, and the password is written on a card in a drawer. The password is not changed when employees leave | Patient information could be accessed without permission, resulting in privacy violations. The clinic would also have difficulty determining who accessed the records. | Confidentiality | It is unknown whether former employees can still access the records application or whether any previous record access was authorized. |
| SC-03 | Staff laptops | EV\-WKS\-01 \(Update status report \(IT contractor, 13 March 2026\)\); EV\-WKS\-02 \(IT contractor statement\) | An attacker could take advantage of outdated software to install malware on a clinic laptop | Two laptops have not received security updates in 90 days. Employees continue to postpone restarting the laptops, and no one is responsible for following up | Malware could expose patient information, alter data, or prevent staff from accessing systems needed for patient care | Confidentiality, Integrity, Availability | It is unknown whether the laptops have been compromised or whether the missing updates have been exploited |
| SC-04 | Public information website | EV\-WEB\-01 \(Website certificate details \(captured 13 March 2026\)\); EV\-WEB\-02 \(Renewal process note\); EV\-WEB\-03 \(What the public website actually holds\) | Staff could forget to renew the website's security certificate before it expires | The certificate is renewed manually and there is no reminder or designated person responsible for renewing it | Patients could receive security warnings when visiting the website, causing them to question its legitimacy or preventing them from accessing clinic information | Availability | It is unknown whether the certificate renewal has already been scheduled |
| SC-05 | Backup archive | EV\-BAK\-01 \(Backup job history\); EV\-BAK\-02 \(Restore testing statement\); EV\-BAK\-03 \(Backup drive photo\) | Ransomware could encrypt both the clinic's files on the reception workstation and the connected backup drive | The backup drive remains connected to the workstation, the last successful backup was 14 days ago and there are no additional backup copies. The clinic has never tested restoring its data | The clinic could lose important information and have difficulty recovering patient records, which could delay patient care and disrupt daily operations | Integrity, Availability | It is unknown whether the existing back up can successfully restore the clinic's data |

## Email analysis
1. The sender's email address does not match the clinic's or the scheduling vendor's actual domain
2. The email requests the employee's username and current password through an unfamiliar link
3. The email creates a sense of urgency by threatening to close the scheduling account within 2 hours

**Safe response / reporting step:** I would not click the link, respond to the email, or provide any login information. I would report the email to the IT contractor or manager. I would also contact the scheduling vendor using their known contact information to verify the request

**Suspicious vs proven:** The email contains several warning signs that suggest it could be a phishing attempt. However, receiving the email does not prove that someone's account has been compromised. I would need to determine whether anyone clicked the link or provided their credentials and review the account's login activity.
