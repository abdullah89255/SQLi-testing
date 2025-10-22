# SQLi-testing
Nice — SQLi is one of those classic bugs where automation *really* helps. Short answer up front:

**Top automated tools (my pick):**

* **sqlmap** — the go-to, most powerful CLI automation for detecting & exploiting SQLi. ([GitHub][1])
* **Burp Suite Professional** (Scanner + Intruder + extensions like **SQLiPy**) — best when you want an interactive, configurable workflow and fewer false positives. Great for chaining automated checks with manual verification. ([PortSwigger][2])
* **DAST scanners / commercial** (Acunetix, Netsparker / Invicti, Detectify) — useful for broader site scans that surface SQLi among other issues (more GUI, reporting, CI integration). ([escape.tech][3])
* **Vega** (free GUI scanner) — lightweight option that detects SQLi and XSS if you want a simple GUI scan. ([TechRadar][4])

Below I’ll give a recommended workflow, quick examples (sqlmap + Burp integration), pros/cons, and safety/legal notes.

# Recommended workflow

1. **Passive discovery + mapping** — identify endpoints, parameters, cookies, headers to test. (Burp / proxy + crawling / web-recon)
2. **Automated detection (sqlmap + DAST)** — run targeted sqlmap checks for confirmed injectable params; run a DAST scan across the asset for coverage. ([GitHub][1])
3. **Verify & triage (Burp)** — use Burp to replay/verify, tune payloads, inspect responses, and reduce false positives. Use Burp Scanner (Pro) and SQLiPy to call sqlmap from Burp when helpful. ([PortSwigger][2])
4. **Exploit / extract (only with permission)** — if you have authorization, use sqlmap’s extraction features; otherwise stop at PoC. ([StationX][5])

# sqlmap — quick practical commands

(Replace example URL/params with your authorized target.)

Basic detection on a GET param:

```
sqlmap -u "http://target/page.php?id=1" --batch --risk=3 --level=2 --dbs
```

POST data:

```
sqlmap -u "http://target/login.php" --data="username=admin&password=pass" --batch --dbs
```

Use a proxy (route through Burp for manual review):

```
sqlmap -u "http://target/page.php?id=1" --proxy="http://127.0.0.1:8080" --batch --dbs
```

Common useful flags:

* `--cookie="SESSION=xxx"` to include session cookies.
* `--tamper=between,space2comment` to try evasion for WAFs (be selective).
* `--technique=BEUST` to limit techniques (Boolean, Error, Union, Stacked, Time).
* `--random-agent` to rotate user-agents.
* `--threads=5` (careful — aggressive).
  Always review `sqlmap --help` and the project wiki for full options. ([GitHub][1])

# Burp tips

* Use **Active Scan** (Burp Pro) to detect SQLi automatically and **Intruder** for custom attacking sequences. ([PortSwigger][2])
* Install **SQLiPy** (BApp Store) to launch sqlmap from Burp or export requests to sqlmap. This combines Burp’s request capture with sqlmap’s automation. ([PortSwigger][6])

# Pros / Cons (short)

* **sqlmap** — + extremely powerful, customizable, fast for single endpoints; − CLI, steeper learning curve, noisy. ([GitHub][1])
* **Burp Pro** — + excellent manual + automated mix, lower false positives, extensions; − paid license for full scanner. ([PortSwigger][2])
* **DAST scanners (Acunetix/Netsparker/Detectify/Vega)** — + broad coverage, reports, CI support; − commercial cost, can produce false positives. ([TechRadar][4])

# Best practices & tips

* **Always have written authorization** before testing. Unauthorized testing = illegal. (sqlmap warns about this.) ([GitHub][1])
* Start with **non-destructive** testing (union/boolean checks) before time-based or payloads that may modify DB.
* Use **tamper scripts** sparingly and test side-effects.
* Combine tools — use DAST to find candidates, sqlmap to confirm/exploit, and Burp to validate and write PoCs. ([StationX][5])

# If you want, I can:

* give a **ready-to-run sqlmap command set** for a list of URLs/parameters (paste them), or
* produce a **Burp → sqlmap** short tutorial showing how to export a request and run sqlmap against it, or
* recommend **specific Burp extensions / sqlmap tamper scripts** for WAF evasion.

Which of those would you like next? (I’ll assume you have authorization for the target.)

[1]: https://github.com/sqlmapproject/sqlmap/wiki/usage?utm_source=chatgpt.com "Usage · sqlmapproject/sqlmap Wiki"
[2]: https://portswigger.net/burp/documentation/desktop/testing-workflow/input-validation/sql-injection/testing?utm_source=chatgpt.com "Testing for SQL injection vulnerabilities with Burp Suite"
[3]: https://escape.tech/blog/top-vulnerability-scanning-tools-2025/?utm_source=chatgpt.com "Top Vulnerability Scanning tools 2025"
[4]: https://www.techradar.com/best/best-free-web-security-scanners-of-year?utm_source=chatgpt.com "Best free web security scanner of 2025"
[5]: https://www.stationx.net/sqlmap-tutorial/?utm_source=chatgpt.com "SQLmap Tutorial for Beginners 2025 (+Free PDF)"
[6]: https://portswigger.net/support/using-burp-with-sqlmap?utm_source=chatgpt.com "Using Burp with SQLMap"

