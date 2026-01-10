# Web Application Security Lab – DVWA

## Project Overview

This project demonstrates a complete **Web Application Security Lab** built within a controlled virtual environment.  
The main objective is to analyze common web application vulnerabilities, observe how they manifest at the **application**, **network**, and **log** levels, and understand both vulnerability assessment and defensive security concepts.

The lab focuses on:

- Web application attack surface assessment
- Client-side and server-side vulnerabilities
- Traffic inspection and log correlation
- Secure development awareness

All activities were performed strictly inside a private virtual lab for educational purposes only.

---

## Lab Environment

- **Attacker Machine:** Kali Linux (VM)
- **Target Machine:** Ubuntu Linux (VM)
- **Web Server:** Apache
- **Backend:** PHP + MariaDB
- **Vulnerable Application:** Damn Vulnerable Web Application (DVWA)
- **Network:** Internal / Host-only network

The backend database was initialized, and the application was successfully authenticated and configured before testing.

---

## Tools Used

- Apache HTTP Server
- PHP
- MariaDB
- Damn Vulnerable Web Application (DVWA)
- Nmap
- Nikto
- Wireshark
- Linux system logs (Apache access/error logs)

---

## Vulnerabilities Tested

- **Cross-Site Scripting (XSS)**
  - Reflected XSS
  - Stored XSS
  - DOM-based XSS
- **SQL Injection**
  - Union-based SQL Injection
  - Blind SQL Injection (Boolean-based)

---

## Findings & Analysis

### Cross-Site Scripting (XSS)

#### 1. Reflected XSS

- **Entry Point:** GET parameter
- **Payload Example:**
  ```html
  <script>
    alert(1);
  </script>
  ```

**Browser Behavior:**

- JavaScript executed immediately after submission
- Alert box confirms successful injection

**Evidence:**

- Alert dialog displayed in the browser
- HTTP request/response containing injected payload
- Wireshark capture of the HTTP GET request

**Potential Impact:**

- Session compromise risks
- Client-side security violations
- User trust and data integrity concerns

#### 2. Stored XSS

- **Entry Point:** POST form (Guestbook module)
- **Payload Example:**
  ```html
  <script>
    alert("stored");
  </script>
  ```

**Browser Behavior:**

- Payload stored in the backend database
- JavaScript executed whenever the page is viewed
- Script executed for all users accessing the page

**Evidence:**

- Stored HTML content rendered in the page
- Apache access logs showing POST requests
- Wireshark capture of POST HTTP traffic

**Potential Impact:**

- Persistent client-side security risks
- Exposure of user sessions
- Increased attack surface over time

#### 3. DOM-based XSS

- **Entry Point:** URL parameter (`default`)
- **Payload Example:**
  ```html
  <script>
    alert(1);
  </script>
  ```

**Browser Behavior:**

- Payload executed entirely on the client side
- JavaScript execution occurs without server-side processing
- Server response remains unchanged

**Evidence:**

- JavaScript execution observed in the browser
- Wireshark capture showing encoded payload in GET request
- No corresponding malicious behavior in server-side logs

**Potential Impact:**

- Client-side security risks
- Reduced visibility in traditional server-side logging

---

### SQL Injection

#### Union-Based SQL Injection

- **Testing Concept:**
  ```sql
  UNION SELECT 1,2
  ```

**Fingerprinting:**

- database()
- user()
- version()

**Enumeration:**

- information_schema.tables
- information_schema.columns

**Observed Exposure:**

- User-related data fields
- Application metadata

**Behavior:**

- Data extracted and displayed directly in the web page
- Clear confirmation of SQL Injection vulnerability

---

#### Blind SQL Injection (Boolean-based) — DVWA (Security: Low)

In this phase, Blind SQL Injection was exploited where SQL query results were not directly displayed.

**Methodology:**

- Determine the length of the database name using True/False conditions:
  ```sql
  length(database())
  ```

**Extract the database name character-by-character using:**

- ASCII(SUBSTRING(database(), position, 1))

**Observed Result:**

- database() value identified within the test environment

**Character Extraction:**

- d = 100
- v = 118
- w = 119
- a = 97

**Evidence:**

- Browser response differences (exists vs missing)
- Apache access.log entries with encoded payloads
- Wireshark captures correlating timestamps and requests

---

## Evidence

Evidence for this project includes:

- Screenshots demonstrating vulnerability behavior
- Apache access log snippets showing malicious requests
- Network captures (pcap) illustrating HTTP traffic patterns

All evidence is stored in the `evidence/` directory.

---

## Recommended Mitigations

The following mitigations represent **defensive best practices** that could be applied in a production environment to prevent or reduce the impact of the identified vulnerabilities.  
These controls were **not implemented** in this lab, as the focus was on vulnerability discovery, exploitation, and analysis.

- Use **Prepared Statements / Parameterized Queries** to prevent SQL Injection
- Implement output encoding and strict input validation to mitigate XSS
- Apply **Content Security Policy (CSP)** headers to reduce XSS impact
- Avoid verbose error messages to limit information disclosure
- Enforce least-privilege access for database users

---

## Conclusion

This lab provided hands-on experience with common web application vulnerabilities and demonstrated how security issues manifest across multiple layers: browser behavior, server logs, and network traffic.  
The project reinforces key concepts in **Web Security**, **Traffic Analysis**, and **Digital Forensics**, and highlights the importance of secure coding practices and layered defenses.

---

## Scope & Ethics

All testing activities were conducted within a controlled virtual lab environment using self-owned virtual machines.  
No external systems or networks were targeted.  
This project is intended strictly for educational purposes.
