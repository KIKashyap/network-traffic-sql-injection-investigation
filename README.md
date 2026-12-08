#Network Traffic Analysis and SQL Injection Attack Investigation
A packet-level investigation of captured network traffic using Wireshark, focused on HTTP communication, SQL injection test activity, and potential exposure of login-related information.
Project overview
This project documents the analysis of a captured packet file. The investigation examines:
- TCP connection establishment to the target web service.
- HTTP POST requests containing SQL injection test patterns, including UNION SELECT, PG_SLEEP(5), and an xp_cmdshell-related expression.
- Login-related HTTP request data containing the form values username=user and password=pass.
- A server response that appears to contain password-hash data.
- Security implications and recommended defensive controls.
The report distinguishes packet-level observations from outcomes that cannot be established from the capture alone. For example, the presence of an injection payload does not by itself prove successful exploitation or command execution.
Repository contents
.
├── README.md
├── report/
│   └── investigation-report.pdf
└── evidence/
    └── screenshots/
        ├── wireshark-evidence-01.png
        ├── wireshark-evidence-02.png
        └── ...
The screenshots are supporting evidence extracted from the report. The original packet capture and the CSV file are not included in this package yet.
Tools and techniques
- Wireshark — packet inspection and display-filter-based analysis.
- HTTP analysis — inspection of request methods, form fields, and server responses.
- TCP analysis — review of SYN, SYN-ACK, and ACK packets.
- SQL injection pattern identification — review of SQL-related strings in HTTP traffic.
Investigation workflow
1. Reviewed TCP connection attempts and the three-way handshake.
2. Filtered HTTP traffic for SQL injection-related strings.
3. Inspected login-related POST requests and corresponding response traffic.
4. Documented observed security weaknesses and potential impact.
5. Developed remediation recommendations.
Key observations
- TCP traffic shows a connection sequence involving the target web service on port 80.
- HTTP requests contain SQL injection test patterns, including a UNION SELECT-style payload and a PG_SLEEP(5) expression.
- The traffic includes an xp_cmdshell-related expression. Its presence indicates an attempted test; it does not independently prove operating-system command execution.
- A captured POST request contains the form values username=user and password=pass.
- A server response appears to contain password-hash data; the exact nature of that data should be verified against the source application.
For the full packet-level walkthrough, filters, screenshots, findings, and recommendations, see [investigation-report.pdf](report/investigation-report.pdf).
Remediation recommendations
The report discusses the following defensive measures:
- Use parameterized queries or prepared statements.
- Enforce HTTPS and avoid returning secrets or password hashes in client-facing responses.
- Apply server-side input validation.
- Follow the principle of least privilege for database accounts.
- Enable appropriate logging and monitor suspicious web/database activity.
- Keep application and database components patched.
- Disable dangerous database features such as xp_cmdshell when they are not required.
- Use multi-factor authentication and review account/session activity.
Scope and limitations
This repository documents analysis of the available packet evidence. It does not claim that every attempted payload succeeded. Successful authentication, data extraction, password cracking, or operating-system command execution should only be reported when supported by corresponding packet evidence or validation in the application environment.

The original packet capture and supporting CSV have not been published in this repository package. If they are added later, they should first be reviewed for credentials, session cookies, tokens, personal information, internal host details, and other sensitive data.
Responsible use
This work is intended for educational and defensive security analysis. Perform packet inspection and security testing only on systems and traffic that you own or are explicitly authorized to examine.
Author
Kashyap Ghete
