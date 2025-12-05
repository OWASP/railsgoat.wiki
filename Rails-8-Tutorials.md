# Rails 8 Security Tutorials

Welcome to the Rails 8 security tutorials! Rails 8 was released in November 2024 and includes several security improvements while maintaining backward compatibility with most security patterns from Rails 5.

## Important Note About Rails 8

**Good News**: Most vulnerabilities from Rails 5 still apply to Rails 8, making RailsGoat highly relevant for Rails 8 security training!

**Why?** Because most web application vulnerabilities are caused by **developer mistakes**, not framework flaws. Even with Rails 8's improved defaults, developers can still introduce security issues by:
- Disabling built-in protections
- Using unsafe methods like `.html_safe`
- Writing custom authentication logic
- Not validating user input properly
- Exposing sensitive data through APIs

## Rails 8 Tutorials by OWASP Top 10 Category

### [A1 - Injection](./R5-A1-Injection)
SQL Injection, Command Injection, and other injection attacks remain the same in Rails 8.

**Rails 8 Note**: All Rails 5 injection vulnerabilities still apply. See individual tutorials for details.

**NEW in Rails 8**: [A1 - Regular Expression Denial of Service (ReDoS)](./R8-A1-ReDoS)

### [A2 - Broken Authentication and Session Management](./A2-Broken-Authentication-and-Session-Management)
Authentication and session vulnerabilities from Rails 5 still apply to Rails 8.

**Rails 8 Improvement**: New authentication generator makes secure auth easier. See [Rails 8 Authentication Improvements](./R8-A2-Authentication-Improvements)

### [A3 - Cross-Site Scripting "XSS"](./A3-XSS)
XSS vulnerabilities from Rails 5 still apply to Rails 8.

**Rails 8 Improvement**: Enhanced Content Security Policy (CSP) support. See tutorial for mitigation notes.

### [A4 - Insecure Direct Object Reference](./A4-IDOR)
IDOR vulnerabilities from Rails 5 still apply to Rails 8.

**Rails 8 Note**: Parameter handling improvements with `params.expect()` can help prevent IDOR when used correctly.

### [A5 - Security Misconfiguration](./R4-A5-Security-Misconfiguration)
Security misconfiguration issues from Rails 5 still apply to Rails 8.

**Rails 8 Improvement**: Better defaults, but developers can still misconfigure.

### [A6 - Sensitive Data Exposure](./A6-Sensitive-Data-Exposure)
Data exposure vulnerabilities from Rails 5 still apply to Rails 8.

**Rails 8 Improvement**: New `params.expect()` method provides stricter parameter filtering. See [Rails 8 Parameter Handling](./R8-A6-Parameter-Handling)

### [A7 - Missing Function Level Access Control](./A7-Missing-Function-Level-Access-Control)
Authorization vulnerabilities from Rails 5 still apply to Rails 8.

**Rails 8 Note**: No framework changes affect this vulnerability category.

### [A8 - Cross Site Request Forgery](./R4-A8-Cross-Site-Request-Forgery)
CSRF vulnerabilities from Rails 5 still apply to Rails 8.

**Rails 8 Note**: CSRF protection remains enabled by default, but can still be disabled.

### [A9 - Using Components with Known Vulnerabilities](./A9-Using-Components-with-Known-Vulnerabilities)
Dependency vulnerabilities from Rails 5 still apply to Rails 8.

**Rails 8 Improvement**: Importmaps by default may reduce JavaScript dependency surface area.

### [A10 - Unvalidated Redirects and Forwards](./A10-Unvalidated-Redirects-and-Forwards)
Open redirect vulnerabilities from Rails 5 still apply to Rails 8.

**Rails 8 Note**: No framework changes affect this vulnerability category.

---

## Rails 8 Specific Topics

### New Security Features in Rails 8

- **[ReDoS Protection (NEW)](./R8-A1-ReDoS)** - Automatic 1-second timeout on regular expressions
- **[Authentication Generator Improvements](./R8-A2-Authentication-Improvements)** - Secure auth out-of-the-box
- **[Enhanced Parameter Handling with params.expect()](./R8-A6-Parameter-Handling)** - Stricter parameter filtering
- **[Content Security Policy (CSP) Enhancements](./R8-A3-CSP-Improvements)** - Better XSS protection

### Migration Guides

- **[What Changed From Rails 5 to Rails 8?](./Rails-8-Changes-From-Rails-5)** - Comprehensive security comparison
- **[Updating RailsGoat Vulnerabilities for Rails 8](./R8-Migration-Notes)** - How existing tutorials apply to Rails 8

---

## Extras - Beyond OWASP Top 10

[Extras - URLs vs URIs](./Extras---URLs-vs-URIs)

[Extras - Mass Assignment](./Extras:-Mass-Assignment)

[Extras - Remote Code Execution](./Extras:-Remote-Code-Execution)

[Extras - Logic Flaws](./Extras:-Logic-Flaws)

---

## Quick Summary: Rails 5 vs Rails 8 Security

| Vulnerability Type | Rails 5 | Rails 8 | Change? |
|-------------------|---------|---------|---------|
| SQL Injection | Vulnerable if using string interpolation | Same | ❌ No change |
| Command Injection | Vulnerable if using system() with user input | Same | ❌ No change |
| XSS | Vulnerable if using .html_safe | Same | ❌ No change |
| CSRF | Protected by default (can be disabled) | Same | ❌ No change |
| IDOR | Vulnerable if using params instead of session | Same | ❌ No change |
| Weak Passwords | Vulnerable if using MD5 | Same | ❌ No change |
| Open Redirects | Vulnerable if not validating URLs | Same | ❌ No change |
| **ReDoS** | No protection | **Auto timeout** | ✅ **NEW** |
| Authentication | Manual implementation needed | **Generator available** | ✅ Improved |
| Parameter Filtering | params.permit() | **params.expect()** | ✅ Enhanced |
| CSP | Supported | **Enhanced** | ✅ Improved |

**Bottom Line**: Rails 8 makes it *easier* to build secure apps with better defaults and tools, but the same vulnerabilities exist when developers make mistakes or disable security features.
