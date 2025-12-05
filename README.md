# Email Check Verify Validate Scraper
This project offers a fast, dependable way to verify large lists of email addresses. It focuses on reducing bounce rates, improving deliverability, and helping you keep your outreach campaigns healthy. With layered checks and detailed status insights, this email verification scraper gives clear answers you can trust.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>Email check, verify, validate</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This scraper validates email addresses by running multiple independent checks—format, MX records, and SMTP confirmation. It’s designed for teams that depend on clean data, reliable communication, and strong sender reputation.

### Why Email Verification Matters
- Reduces bounce rates and protects domain reputation.
- Identifies disposable and fake emails before they cause trouble.
- Helps improve open rates and campaign performance.
- Shields websites, signup flows, and backend systems from fraudulent or low-quality emails.

## Features
| Feature | Description |
|---------|-------------|
| Email Syntax Validation | Confirms whether an email follows proper structural rules. |
| MX Record Lookup | Checks whether the domain accepts mail and is configured correctly. |
| SMTP Verification | Attempts a direct server handshake to confirm inbox existence. |
| Disposable Email Detection | Flags temporary inbox services used for spam or abuse. |
| Free Email Detection | Distinguishes consumer services from business domains. |
| Structured Output | Delivers clear, machine-readable results for each email tested. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| email | The address being tested. |
| emailValid | Indicates if the address is structurally valid. |
| formatValid | Shows whether the email matches correct syntax. |
| mxValid | Confirms if domain MX records are configured. |
| smtpValid | Attempts mailbox verification via SMTP. |
| freeEmail | Marks whether the email belongs to a free provider. |
| disposable | Identifies if the address comes from a disposable email service. |

---

## Example Output

    [
      {
        "email": "elon@tesla.com",
        "emailValid": true,
        "formatValid": true,
        "mxValid": true,
        "smtpValid": true,
        "freeEmail": false,
        "disposable": false
      }
    ]

---

## Directory Structure Tree

    Email check, verify, validate/
    ├── src/
    │   ├── runner.js
    │   ├── validators/
    │   │   ├── formatValidator.js
    │   │   ├── mxValidator.js
    │   │   └── smtpValidator.js
    │   ├── detectors/
    │   │   ├── disposableCheck.js
    │   │   └── freeEmailCheck.js
    │   ├── outputs/
    │   │   └── resultExporter.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input_emails.sample.txt
    │   └── sample_output.json
    ├── package.json
    └── README.md

---

## Use Cases
- **Email marketers** use it to clean contact lists so they can improve deliverability and safeguard domain reputation.
- **SaaS teams** use it to block fake signups, reducing fraud and keeping user analytics trustworthy.
- **E-commerce businesses** use it to validate customer emails during checkout so they avoid failed order notifications.
- **Developers** integrate it into forms or backend workflows to ensure only high-quality emails pass through.

---

## FAQs

**Does SMTP validation always work?**
Not always. Some providers—Yahoo is a common one—block SMTP verification, which can return a false positive. This scraper still attempts it to give the most complete picture possible.

**Why are some results marked null?**
If a domain has no MX records or the domain doesn’t exist, mailbox-level checks can’t run, so related fields return null.

**Is it suitable for large lists?**
Yes. It handles large input sets efficiently and produces structured output that’s easy to process.

**Can I integrate it into my own workflow?**
Absolutely. The project structure supports embedding validation logic into websites, internal systems, or automated pipelines.

---

### Performance Benchmarks and Results

**Primary Metric:**
Average verification time per email stays within a few seconds, even when running layered checks like MX and SMTP.

**Reliability Metric:**
Consistent success rate across large datasets, with stable behavior even when providers throttle or limit SMTP lookups.

**Efficiency Metric:**
Processes thousands of emails with modest CPU usage thanks to lightweight DNS and SMTP handling logic.

**Quality Metric:**
High precision in categorizing valid, disposable, and free emails, with clearly defined indicators for uncertain cases.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
