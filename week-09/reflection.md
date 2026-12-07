# Week 9 Reflection - Vault Exchange Digital Trust

**Student Name:** Aisha Shadrawy

**Week:** 9

1. What clicked for you this week?

```text
I have a better understanding of how certificates work and why they are needed. Actually creating my own certificate and seeing why certain tests passed and others failed helped me understand the material better.
```

2. What's still confusing?

```text
I still get a little confused when it comes to the certificate chain and the different certificate authorities. I think with more practice and repetition, I will eventually become more comfortable with it
```

3. How does this week's material connect to a cybersecurity career path you're interested in?

```text
I am interested in cloud security and ethical hacking, so understanding how secure connections work is something I need to know. I enjoy troubleshooting and figuring out why something isn't working. This week's lab helped me understand how to identify different certificate and connection issues. 
```

4. One thing you would tell a friend just starting this course:

```text
Don't get discouraged if you don't understand everything the first time. For me, actually doing the labs helps me understand the information better than just reading about it. Sometimes it takes doing something more than once for it to click. 
```

## Professional Growth Check

- [x] I can explain why a working key’s label does not prove who owns it.

- [x] I can read the digital badge and describe the list of signing offices I actually saw.

- [x] I can explain the service’s key, its badge application, the office’s key, and the finished badge.

- [x] I can explain why correct information passed and why an intentionally wrong input was refused.

- [x] I can tell the difference between a service not answering and its badge failing a check.

- [x] I can share useful screenshots while keeping private keys and passwords secret.

## Portfolio Deliverable 3 Reflection

Write 5–7 sentences. What can a correctly checked digital badge tell you about the service? What can it NOT promise? Describe one problem using the message you actually saw, and explain what you checked next. Compare the real website with your practice service. You may start with “I used to think…”, “My check showed…”, and “I now know…”.

```text
I used to think that if a website had a valid certificate, it meant that the website was safe. I now understand that a certificate helps verify the identity of the service, but it doesn't necessarily mean the website is safe. During the lab, I received a hostname mismatch message when I used the wrong hostname. I checked the name on the certificate and compared it to the name I was trying to verify. When comparing example.com to the certificate I created, I noticed the difference in how the certificates were issued and trusted. The certificate I created was only trusted because I specifically selected my CA. This lab helped me understand that connecting to a service and actually trusting its identity are two different things. 
```
