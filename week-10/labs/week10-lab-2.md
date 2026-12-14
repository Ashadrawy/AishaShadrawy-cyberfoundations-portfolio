# Week 10 — Lab 2: Prioritize Risks and Recommend Controls

Learner: Aisha Shadrawy
Case: Cloud Heights Family Clinic — Risk & Threat Investigation
Scenario date: Friday 13 March 2026, 09:00 (clinic local time)
Report generated: 2026-12-14T02:21:29.849Z
Study mode: Guided (hints available)

Completion checklist: all required work for Lab 2 is present.

## Risk ratings

| ID | Asset | Likelihood | Why | Impact | Why | Score (L x I) | Classroom band |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SC-01 | Appointment scheduling account | 3 | According to EV\-REC\-01 and EV\-REC\-03, employees receive suspicious emails regularly, and the scheduling account only requires a password. There is no second step to verify the user's identity | 2 | Unauthorized access could result in appointments being changed or canceled, disrupting the clinic's schedule and delaying patient care | 6 | High (6–9) |
| SC-02 | Patient records application | 3 | According to EV\-REC\-OFF\-01 and EV\-REC\-OFF\-03, four employees share the same login, the password is easily accessible and it is not changed when employees leave | 3 | Unauthorized access could expose confidential patient information. Since employees share the same account, it would also be difficult to determine who accessed the records | 9 | High (6–9) |
| SC-03 | Staff laptops | 2 | According to EV\-WKS\-01 and EV\-WKS\-02, two laptops have not received security updates in 90 days, although the other seven have received recent updates. The outdated laptops are used daily, but it is unknown whether their specific vulnerabilities have been exploited | 3 | Malware could expose patient information, damage files, or prevent employees from accessing systems needed for patient care | 6 | High (6–9) |
| SC-04 | Public information website | 3 | According to EV\-WEB\-01 and EV\-WEB\-02, the certificate expires in 7 days. There is no designated person responsible for renewing it, and previous renewals were not completed until browser warnings appeared | 1 | Patients may have difficulty accessing clinic information. However, the website does not contain patient records, and the clinic can continue its daily operations. | 3 | Medium (3–4) |
| SC-05 | Backup archive | 2 | According to EV\-BAK\-01 and EV\-BAK\-03, the only backup drive remains connected to the workstation, making it vulnerable to ransomware if the workstation becomes infected. However, Ransomware activity has not been established | 3 | The last successful backup was 14 days ago and the clinic has never tested restoring its data. If the original files and backup were damaged, the clinic could close important patient information and experience significant delays in patient care. | 6 | High (6–9) |

Bands (1–2 low, 3–4 medium, 6–9 high) are a classroom teaching aid, not a compliance standard.

## Priority risks
- SC-02 — Patient records application
- SC-05 — Backup archive

**Why these:** I chose these two because protecting patient information and ensuring the clinic can recover its data are important to patient safety. Unauthorized access could violate patient privacy, while losing patient records could interfere with the care patients receive. Both situations could have serious consequences for the clinic.

## Recommended controls
### SC-02
- **Control:** Create individual accounts for each employee, provide access based on their job responsibilities, and deactivate accounts when employees leave
- **How it helps:** Individual accounts would allow the clinic to determine which account accessed patient records. Removing access when employees leave would also reduce the possibility of unauthorized access
- **Risk remaining afterwards:** Employees could still misuse their own accounts, or their login credentials could be stolen. The clinic would still need to monitor access to patient records

### SC-05
- **Control:** Maintain an additional backup that is separate from the workstation, schedule regular backups, and perform routine restoration tests
- **How it helps:** Having separate backup would reduce the possibility of losing both the original files and backup during a ransomware attack. Restoration testing would help determine whether the data can actually be recovered
- **Risk remaining afterwards:** Backups could still fail, become outdated or be damaged. Information entered after the last successful back up could also be lost

## Owner briefing
Word count: 125 (guide: 100–150)

I believe the clinic should first address how employees access patient records and how patient information is backed up. Currently, four employees share the same login, making it difficult to determine who is accessing patient information. I recommend providing each employee with their own account and removing their access when they leave. My other concern is that the clinic has only one backup, which has not been successfully updated in 14 days. The clinic should have an additional backup that is separate from the workstation and regularly test whether the information can be restored. Both recommendations would help protect patient information and reduce interruptions in patient care. However, the clinic would still need to monitor employees access and make sure backups are being completed successfully.
