# OWASP Juice Shop Security Assessment

Lab assessment of OWASP Juice Shop, an intentionally vulnerable app, run locally in Docker on Kali Linux using Burp Suite Community Edition. Authorized lab environment only.

## Finding 1: SQL injection in login
- Severity: High
- Endpoint: POST /rest/user/login
- OWASP category: Injection
- Steps to reproduce:
    - Go to the Juice Shop login page and make sure that Burp proxy is on
    - In the email line enter in a SQL injection and anything in the Password section
    - There should be logs in the 
- Impact: Since the SQL injection was 1=1. Tt is adding condition where everything is true. With -- making it so the query ignores the password check.
    *This makes it so that the attacker can bypass and log in as anybody
- Remediation: Use parameterized queries

![SQL injection login](01-sqli-login-request-response.png)

## Finding 2: BOLA on basket endpoint
- Severity: High
- Endpoint: GET /rest/basket/{id}
- OWASP category: Broken Access Control
- Steps to reproduce:
      -Log in and add an item to the cart
      -In burp there should be a log with the basket
      -Send it to the repeater and change the ID from 1 to 2
      -then you see in the response a basket with 200 which mimics items that are not yours
- Impact: An attacker can change the script due to the predictable nature and scrape any data. No Malware or any credentials needed.
- Remediation: Check on the server that the basket belongs to the logged-in user

![Basket 1 original](03-Original-Basket.png)
![Basket 2 modified](03-Changed-Basket.png)

## Finding 3: Exposed Directory With Sensitive Files
- Severity: High
- Endpoint: /ftp
- OWASP category: Security Misconfiguration
- Steps to Reproduce:
      -Browse to /ftp
      -access confidential file and request blocked error message
- Impact: Attacker gains access Security Framework, Internal file paths, and a stack trace.
- Remediation: Make sure errors with info that Attackers can use are not being generated and not having documents listed on the web server that shouldn't be there.
![Web server Files /ftp](02-ftp-file-findings)
![Web Server Error Block](02-ftp-file-error.png)

