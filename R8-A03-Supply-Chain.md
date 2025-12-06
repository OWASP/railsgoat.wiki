# A03:2025 - Software Supply Chain Failures (Rails 8)

## Overview

Software Supply Chain Failures represent vulnerabilities that arise from insecure dependencies, missing integrity checks, and lack of verification in the software development and delivery process. This is a NEW category in OWASP Top 10 2025, reflecting the increasing importance of supply chain security.

**OWASP 2025 Category**: A03:2025 - Software Supply Chain Failures
**Risk Level**: High
**Rails 8 Status**: Tutorial demonstrates vulnerabilities; Rails 8 provides some protections but requires developer vigilance

---

## What Are Supply Chain Failures?

Supply chain vulnerabilities occur when:
- Third-party dependencies contain security flaws
- External resources are loaded without integrity verification
- Build processes lack security controls
- No inventory (SBOM) exists for tracking components
- Update mechanisms are insecure or unverified

### Real-World Impact

- **British Airways (2018)**: Magecart attack via compromised CDN JavaScript led to theft of 380,000 payment cards
- **SolarWinds (2020)**: Build system compromise affected 18,000+ organizations
- **Codecov (2021)**: Compromised bash uploader script exposed secrets in CI/CD pipelines
- **Log4Shell (2021)**: Widespread vulnerability in commonly-used logging library

---

## Vulnerabilities Demonstrated in RailsGoat

### 1. Missing Subresource Integrity (SRI)

**Location**: `app/views/layouts/application.html.erb:16-17`

RailsGoat loads CDN assets WITHOUT integrity checks:

```erb
<!-- VULNERABLE: No integrity checks -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/jquery@3.6.0/dist/jquery.min.js"></script>
```

**The Risk**: If the CDN is compromised or DNS is hijacked, malicious code can be injected without detection.

**Secure Version**:
```erb
<!-- SECURE: With SRI checks -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css"
      rel="stylesheet"
      integrity="sha384-9ndCyUaIbzAi2FUVXJi0CjmCapSmO7SnpJef0486qhLnuZ2cdeRhO02iuK6FUUVM"
      crossorigin="anonymous">

<script src="https://cdn.jsdelivr.net/npm/jquery@3.6.0/dist/jquery.min.js"
        integrity="sha384-vtXRMe3mGCbOeY7l30aIg8H9p3GdeSe4IFlP6G8JMa7o7lXvnz3GFKzPxzJdPfGK"
        crossorigin="anonymous"></script>
```

### 2. Outdated Dependencies

**Location**: `Gemfile.lock`

Applications may use gems with known Common Vulnerabilities and Exposures (CVEs).

**Check Your Dependencies**:
```bash
# Install bundler-audit
gem install bundler-audit

# Check for vulnerabilities
bundle audit check --update
```

**Common Vulnerable Gems**:
- `nokogiri` - Frequently has XML parsing CVEs
- `rails` - Occasionally has security advisories
- `rack` - Web server interface vulnerabilities
- `puma` - HTTP server vulnerabilities

### 3. No Dependency Integrity Validation

**The Risk**: `Gemfile.lock` can be modified, and gems can be replaced with malicious versions without detection.

**Mitigation**:
- Use checksums for gem verification
- Implement dependency signing
- Use private gem servers for internal gems
- Regular security audits of dependencies

### 4. Insecure Gem Sources

**Vulnerable `Gemfile`**:
```ruby
# DON'T DO THIS
source 'http://rubygems.org'  # Insecure HTTP!
```

**Secure `Gemfile`**:
```ruby
# CORRECT: Use HTTPS
source 'https://rubygems.org'
```

**Note**: RailsGoat correctly uses HTTPS, but many legacy applications don't.

### 5. Missing Software Bill of Materials (SBOM)

**The Problem**: Without an SBOM, you can't:
- Track all components in your application
- Respond quickly to vulnerability disclosures
- Understand your complete attack surface
- Meet compliance requirements

**Generate an SBOM**:
```bash
# Using CycloneDX
gem install cyclonedx-ruby
cyclonedx-ruby -p

# Using SPDX format
# (Various tools available)
```

---

## Demonstration Endpoints

RailsGoat provides educational endpoints to explore supply chain vulnerabilities:

### 1. Supply Chain Overview

```bash
GET /tutorials/supply_chain
```

Returns comprehensive information about supply chain vulnerabilities including:
- Missing SRI vulnerability details
- Outdated dependency risks
- SBOM recommendations
- Real-world CVE examples (British Airways, Magecart)

**Example Response**:
```json
{
  "vulnerabilities": [
    {
      "type": "Missing Subresource Integrity (SRI)",
      "location": "app/views/layouts/application.html.erb",
      "description": "CDN assets loaded without integrity checks",
      "impact": "If CDN is compromised, malicious code can be injected",
      "cve_example": "Similar to British Airways breach (2018) via Magecart"
    },
    ...
  ],
  "secure_example": {
    "vulnerable": "<script src=\"https://cdn.example.com/lib.js\"></script>",
    "secure": "<script src=\"https://cdn.example.com/lib.js\" integrity=\"sha384-hash\" crossorigin=\"anonymous\"></script>"
  }
}
```

### 2. Dependency Scanning Simulation

```bash
GET /tutorials/check_dependencies
```

Simulates dependency vulnerability scanning and provides recommendations for security tools.

**Example Response**:
```json
{
  "status": "scan_complete",
  "message": "This endpoint simulates dependency vulnerability scanning",
  "note": "Run 'bundle audit' or 'bundle-audit check' in your terminal",
  "example_vulnerabilities": [
    {
      "gem": "rails",
      "version": "8.0.4",
      "advisory": "Check https://rubysec.com for any advisories",
      "severity": "varies"
    }
  ],
  "recommended_tools": [
    "bundle-audit - https://github.com/rubysec/bundler-audit",
    "Dependabot - https://github.com/dependabot",
    "Snyk - https://snyk.io",
    "OWASP Dependency-Check"
  ]
}
```

---

## Testing Supply Chain Vulnerabilities

### Manual Testing

1. **View the Vulnerable CDN Inclusion**:
```bash
# Start Rails server
bin/rails server

# View source of any page
curl http://localhost:3000 | grep cdn.jsdelivr.net
```

You'll see CDN assets loaded without `integrity` or `crossorigin` attributes.

2. **Check Dependency Status**:
```bash
# Install bundler-audit
gem install bundler-audit

# Check for vulnerabilities
bundle audit check

# Expected output: List of any known CVEs in dependencies
```

3. **Test Educational Endpoints**:
```bash
# Get supply chain vulnerability overview
curl http://localhost:3000/tutorials/supply_chain | jq

# Get dependency scanning simulation
curl http://localhost:3000/tutorials/check_dependencies | jq
```

### Automated Testing

RailsGoat includes RSpec tests for supply chain endpoints:

```bash
bundle exec rspec spec/controllers/tutorials_controller_spec.rb \
  -e "A03:2025 - Software Supply Chain Failures"
```

Tests verify:
- Supply chain endpoint returns comprehensive vulnerability information
- Missing SRI vulnerability is documented
- Outdated dependencies are mentioned
- SBOM recommendations are provided
- Secure vs vulnerable examples are shown
- Real-world CVE references are included

---

## Exploitation Scenarios

### Scenario 1: Compromised CDN Attack

**Attack Vector**:
1. Attacker compromises `cdn.jsdelivr.net` (or performs DNS hijacking)
2. Attacker replaces `bootstrap.min.css` or `jquery.min.js` with malicious version
3. Malicious JavaScript executes in all users' browsers
4. Attacker can:
   - Steal session cookies
   - Log keystrokes
   - Redirect to phishing sites
   - Inject crypto-miners
   - Steal form data (payment cards, passwords)

**Why RailsGoat Is Vulnerable**:
- No `integrity` attribute means browser can't verify file hasn't been tampered with
- No `crossorigin` attribute means browser may not enforce CORS
- Application blindly trusts CDN content

**Detection Difficulty**:
- Without SRI, there's NO indication to users or developers that code has been modified
- Can persist for days or weeks before detection

### Scenario 2: Dependency Confusion Attack

**Attack Vector**:
1. Attacker discovers internal gem name used in company's private Gemfile
2. Attacker publishes malicious gem with same name to public RubyGems.org
3. If Gemfile isn't configured correctly, bundler may install public (malicious) version
4. Malicious code executes during `bundle install` or at runtime

**Impact**:
- Code execution during installation
- Backdoor into application
- Data exfiltration
- Supply chain compromise

### Scenario 3: Transitive Dependency Attack

**Attack Vector**:
1. Attacker compromises a gem that your dependencies depend on (transitive dependency)
2. Most developers don't audit transitive dependencies
3. Malicious code gets pulled in automatically
4. Difficult to detect because it's not in your direct `Gemfile`

---

## Mitigation Strategies

### 1. Always Use Subresource Integrity for CDN Assets

**Generate SRI Hash**:
```bash
# For remote resources
curl https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css | \
  openssl dgst -sha384 -binary | \
  openssl base64 -A

# Output: sha384-9ndCyUaIbzAi2FUVXJi0CjmCapSmO7SnpJef0486qhLnuZ2cdeRhO02iuK6FUUVM
```

**Use in ERB**:
```erb
<link href="<%= asset_cdn_url %>"
      rel="stylesheet"
      integrity="sha384-HASH-HERE"
      crossorigin="anonymous">
```

### 2. Regularly Audit Dependencies

**Set Up Automated Scanning**:

```yaml
# .github/workflows/security.yml
name: Security Audit
on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: 3.3
      - run: |
          gem install bundler-audit
          bundle audit check --update
```

**Use Dependabot**:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "bundler"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10
```

### 3. Implement Gem Source Verification

**Secure Gemfile Configuration**:
```ruby
# Gemfile
source 'https://rubygems.org' do
  # Only allow gems from official source
  gem 'rails'
  gem 'pg'
  # ...
end

# For private gems, use separate authenticated source
source 'https://gems.internal.company.com' do
  gem 'company-internal-gem'
end
```

### 4. Generate and Maintain SBOM

**Generate SBOM**:
```bash
# Install CycloneDX
gem install cyclonedx-ruby

# Generate SBOM
cyclonedx-ruby -p -o sbom.json

# Review SBOM
cat sbom.json | jq '.components[] | {name: .name, version: .version}'
```

**Use SBOM for**:
- Vulnerability tracking
- License compliance
- Incident response
- Auditing supply chain
- Meeting regulatory requirements

### 5. Use Lock Files and Verify Checksums

**Best Practices**:
```bash
# Always commit Gemfile.lock
git add Gemfile.lock
git commit -m "Update dependencies"

# Verify bundle integrity
bundle check

# Update dependencies carefully
bundle update --conservative <gem-name>
```

### 6. Prefer Vendored Assets Over CDN

**More Secure Approach**:
```ruby
# Instead of CDN, vendor assets
# package.json
{
  "dependencies": {
    "bootstrap": "5.3.0",
    "jquery": "3.6.0"
  }
}

# Use importmaps (Rails 8 default) or asset pipeline
```

---

## Rails 8 Supply Chain Security Features

### What Rails 8 Provides

1. **Importmaps by Default** (Reduces JavaScript dependencies):
```ruby
# config/importmap.rb
pin "application"
pin "@hotwired/turbo-rails", to: "turbo.min.js"
pin "@hotwired/stimulus", to: "stimulus.min.js"
```

2. **Better Defaults for Asset Loading**:
- Modern JavaScript bundling options (esbuild, rollup, webpack)
- Reduced need for CDN dependencies
- Asset pipeline improvements

3. **Enhanced Security Headers**:
```ruby
# config/environments/production.rb
config.force_ssl = true
config.ssl_options = { hsts: { subdomains: true } }
```

### What Rails 8 DOESN'T Provide

- Automatic SRI for CDN assets (must be added manually)
- Automatic dependency vulnerability scanning (use external tools)
- SBOM generation (use external tools)
- Gem signature verification (Ruby ecosystem limitation)

---

## Prevention Best Practices

### For Development Teams

1. **Audit All Third-Party Dependencies**:
   - Run `bundle audit` before each deployment
   - Review new dependencies before adding
   - Understand transitive dependencies

2. **Use SRI for All External Resources**:
   - CDN stylesheets
   - CDN JavaScript libraries
   - External fonts
   - Any resource loaded from outside your domain

3. **Maintain Up-to-Date SBOM**:
   - Automate SBOM generation in CI/CD
   - Review SBOM during security audits
   - Share SBOM with security team

4. **Implement Dependency Review Process**:
   - Require approval for new dependencies
   - Justify need for each dependency
   - Consider alternatives with better security track records

5. **Monitor Security Advisories**:
   - Subscribe to https://groups.google.com/g/ruby-security-ann
   - Watch https://github.com/rubysec/ruby-advisory-database
   - Enable GitHub security alerts

### For Security Teams

1. **Regular Vulnerability Scans**:
   - Automated daily/weekly scans
   - Integration with CI/CD pipeline
   - Fail builds on high-severity findings

2. **Supply Chain Threat Modeling**:
   - Map all external dependencies
   - Identify critical dependencies
   - Plan incident response for supply chain compromises

3. **Security Policy Enforcement**:
   - Require SRI for all CDN assets
   - Mandate HTTPS for all sources
   - Enforce SBOM generation

---

## Tools and Resources

### Scanning Tools

- **bundler-audit**: https://github.com/rubysec/bundler-audit
- **Dependabot**: https://github.com/dependabot
- **Snyk**: https://snyk.io
- **OWASP Dependency-Check**: https://owasp.org/www-project-dependency-check/
- **Trivy**: https://github.com/aquasecurity/trivy

### SBOM Tools

- **CycloneDX Ruby**: https://github.com/CycloneDX/cyclonedx-ruby
- **SPDX Tools**: https://spdx.dev/tools/
- **Syft**: https://github.com/anchore/syft

### Advisory Databases

- **RubySec**: https://rubysec.com
- **Ruby Advisory Database**: https://github.com/rubysec/ruby-advisory-database
- **National Vulnerability Database**: https://nvd.nist.gov/

### SRI Generators

- **SRI Hash Generator**: https://www.srihash.org/
- **Command line**: `curl URL | openssl dgst -sha384 -binary | openssl base64 -A`

---

## References

- OWASP Top 10 2025: https://owasp.org/Top10/2025/
- Subresource Integrity (SRI): https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity
- CycloneDX SBOM Standard: https://cyclonedx.org/
- NIST Software Supply Chain Security: https://csrc.nist.gov/projects/ssdf
- British Airways Breach Analysis: https://www.riskiq.com/blog/labs/magecart-british-airways-breach/

---

## Summary

Software Supply Chain Failures are a critical security concern in modern web applications. Even with Rails 8's improvements, developers must:

- **Always use SRI for CDN assets**
- **Regularly audit dependencies with `bundle audit`**
- **Generate and maintain SBOM**
- **Use HTTPS for all gem sources**
- **Monitor security advisories**
- **Implement CI/CD security gates**

RailsGoat demonstrates these vulnerabilities by intentionally loading CDN assets without integrity checks. Use the educational endpoints at `/tutorials/supply_chain` and `/tutorials/check_dependencies` to learn more about protecting your supply chain.

**Remember**: Supply chain security is about defense in depth. Multiple layers of protection (SRI, monitoring, auditing, SBOM) work together to mitigate risk.
