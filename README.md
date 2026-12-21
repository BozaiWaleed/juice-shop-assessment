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
- Steps to reproduce: (write your numbered steps)
- Impact: (what an attacker gains)
- Remediation: Check on the server that the basket belongs to the logged-in user

![Basket 1 original](02-bola-basket1-original.png)
![Basket 2 modified](03-bola-baskest2-repeater.png)
