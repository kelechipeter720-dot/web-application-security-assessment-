Web Application Security Assessment

Project Type: Hands-on Cybersecurity Lab Assessment
Focus: Web Application Security, Reconnaissance, Session Handling, File Security and Password Recovery
Environment: Kali Linux (VirtualBox)

Project Overview

This project involved conducting a structured web application security assessment to understand how web applications handle authentication, user sessions, file downloads, and encrypted documents.

The assessment included reconnaissance, HTTP traffic inspection, session analysis, PDF file retrieval and validation, password recovery testing, and security recommendations.

All testing and evidence should remain within the explicitly authorized assessment scope.

Tools and Technologies

Tool| Purpose
Kali Linux| Testing environment
Burp Suite Community Edition| HTTP request interception and analysis
WHOIS| Domain information gathering
WhatWeb| Web technology identification
NSLookup| DNS investigation
Browser Developer Tools| Cookie and browser storage inspection
John the Ripper| Password recovery testing
file| File format identification
pdfinfo| PDF metadata and property inspection

Assessment Methodology

1. Reconnaissance

Performed initial information gathering using:

- WHOIS for domain information.
- WhatWeb for identifying web technologies.
- NSLookup for DNS investigation.
- Identification of an additional hostname during DNS investigation.

Key observation: Identified the web server technology and an additional hostname for scope verification.

2. Burp Suite Proxy Configuration

Configured Burp Suite Community Edition to intercept browser traffic.

- Configured the browser proxy.
- Used "127.0.0.1:8080".
- Inspected HTTP requests and responses.
- Examined authentication and file-download endpoints.

Learning outcome: Improved understanding of HTTP communication and web application traffic analysis.

3. Session Handling and Portal Analysis

Examined application session handling through the PHPSESSID cookie.

- Inspected session information in Burp Suite.
- Examined browser cookie storage using Developer Tools.
- Observed authenticated portal behaviour.
- Reviewed the application's report-listing functionality.

Learning outcome: Developed practical knowledge of session management and authentication security.

4. File Download and Response Analysis

Investigated the application's PDF download functionality.

- Inspected download requests using Burp Suite Repeater.
- Examined HTTP response codes and content types.
- Encountered an HTTP/2 RST_STREAM issue.
- Tested HTTP/1.1 as an alternative.
- Validated retrieved PDF files using "file" and "pdfinfo".

Learning outcome: Improved understanding of HTTP responses, file handling, and PDF validation.

5. PDF Password Recovery Using John the Ripper

Performed password recovery testing against three encrypted PDF files.

PDF 1:

- Used John the Ripper for password recovery.
- Successfully recovered the password.

PDF 2:

- Used John the Ripper for password recovery.
- Successfully recovered the password.

PDF 3:
Extracted the PDF hash in Kali Linux, cracked the password (!@#$%^&) with Hashcat, decrypted patient_report_3.pdf into unlocked_test.pdf using qpdf, and extracted/viewed the pathology report.


Final result: Successfully recovered passwords for all three PDF files.

6. Security Findings and Recommendations

The assessment highlighted several areas requiring security attention.

Security Area| Recommendation
SQL Injection| Implement prepared statements and parameterized queries.
Session Management| Implement secure session handling and cookie protections.
File Access Control| Enforce server-side authorization for every download request.
PDF Encryption| Use strong passwords and modern encryption standards.
Server Configuration| Review HTTP/2 configuration and investigate stream errors.

Skills Developed

- Web application reconnaissance
- DNS investigation
- HTTP traffic interception
- Burp Suite Repeater
- Session and cookie analysis
- File-download investigation
- PDF validation
- Password recovery using John the Ripper
- Wordlist-based password testing
- Security findings documentation
- Vulnerability remediation recommendations

Evidence and Documentation

The project includes screenshots and supporting evidence covering:

1. Terminal reconnaissance.
2. DNS and hostname discovery.
3. Browser proxy configuration.
4. Burp Suite traffic inspection.
5. Session handling and portal observations.
6. PDF download responses.
7. PDF file validation.
8. John the Ripper — first PDF recovery.
9. John the Ripper — second PDF recovery.
10. John the Ripper with "network.txt" — third PDF recovery.

Conclusion

This project provided practical experience with web application security testing, reconnaissance, HTTP traffic analysis, session management, file security, and password recovery.

It strengthened my understanding of how web applications operate and how security weaknesses can be identified, documented, and addressed.

Note: Sensitive information, patient records, authentication cookies, recovered passwords, and private target details have been excluded from this public project documentation.

Here’s the link to my report:  https://drive.google.com/file/d/1gVywZrQZ4SEhPXRLfrtuZ9sJxgUfg3mN/view?usp=drivesdk
