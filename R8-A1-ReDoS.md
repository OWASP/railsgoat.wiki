# A1 - Regular Expression Denial of Service (ReDoS)

## NEW in Rails 8!

Rails 8 introduces automatic protection against Regular Expression Denial of Service (ReDoS) attacks by setting a default 1-second timeout on all regular expression operations.

## What is ReDoS?

Regular Expression Denial of Service (ReDoS) is a vulnerability where maliciously crafted input causes a regular expression engine to evaluate expressions that take exponentially longer to process. This can cause:
- Application hangs or timeouts
- CPU exhaustion
- Denial of service for legitimate users
- Server resource exhaustion

## How ReDoS Works

ReDoS exploits **catastrophic backtracking** in regex engines. When a regex has nested quantifiers or overlapping patterns, the engine may try an exponential number of paths to match the input.

### Example of Vulnerable Pattern

```ruby
# Vulnerable regex with nested quantifiers
email_regex = /^([a-zA-Z0-9_\-\.]+)@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.)|(([a-zA-Z0-9\-]+\.)+))([a-zA-Z]{2,4}|[0-9]{1,3})(\]?)$/

# Malicious input
evil_input = "a" * 100 + "@"

# This causes catastrophic backtracking
if evil_input =~ email_regex
  # This line may never be reached
end
```

### Common Vulnerable Patterns

1. **Nested Quantifiers**: `(a+)+`, `(a*)*`, `(a+)*`
2. **Alternation with Overlap**: `(a|a)*`, `(a|ab)*`
3. **Optional Groups**: `(a*b*)*`

## Rails 5 Behavior (VULNERABLE)

In Rails 5 and earlier, complex regex evaluation could run indefinitely:

```ruby
# Rails 5 - NO TIMEOUT
def validate_username
  username = params[:username]

  # Vulnerable pattern
  pattern = /^(a+)+$/

  # Malicious input: "aaaaaaaaaaaaaaaaaaaaaaaaaaaa!"
  # This hangs the application indefinitely
  if username =~ pattern
    render json: { valid: true }
  else
    render json: { valid: false }
  end
end
```

**Attack Scenario**:
1. Attacker sends: `POST /validate_username` with `username=aaaaaaaaaaaaaaaaaaaaaaaaaaaa!`
2. Regex engine enters catastrophic backtracking
3. Request handler hangs forever
4. Server thread is consumed
5. Repeated requests = Denial of Service

## Rails 8 Behavior (PROTECTED)

Rails 8 automatically sets `Regexp.timeout = 1.0` (1 second):

```ruby
# Rails 8 - AUTOMATIC TIMEOUT
def validate_username
  username = params[:username]
  pattern = /^(a+)+$/

  begin
    if username =~ pattern
      render json: { valid: true }
    else
      render json: { valid: false }
    end
  rescue Regexp::TimeoutError => e
    # Rails 8 raises this after 1 second
    Rails.logger.warn "ReDoS attempt detected: #{e.message}"
    render json: { error: "Invalid input" }, status: :bad_request
  end
end
```

**What Happens**:
1. Attacker sends malicious input
2. Regex evaluation starts
3. After 1 second, `Regexp::TimeoutError` is raised
4. Application handles the error gracefully
5. No denial of service

## Configuration

The default timeout is set in Rails 8, but you can customize it:

```ruby
# config/application.rb
module Railsgoat
  class Application < Rails::Application
    # Default in Rails 8: 1.0 seconds
    # Adjust based on your needs
    Regexp.timeout = 2.0  # 2 seconds

    # To disable (NOT RECOMMENDED):
    # Regexp.timeout = nil
  end
end
```

## Vulnerability Example in RailsGoat

Let's add a vulnerable endpoint to demonstrate ReDoS:

### Vulnerable Code

```ruby
# app/controllers/users_controller.rb
class UsersController < ApplicationController
  # Vulnerable: Complex regex for email validation
  def validate_email
    email = params[:email]

    # Evil regex with nested quantifiers
    pattern = /^([a-zA-Z0-9_\-\.]+)@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.)|(([a-zA-Z0-9\-]+\.)+))([a-zA-Z]{2,4}|[0-9]{1,3})(\]?)$/

    if email =~ pattern
      render json: { valid: true }
    else
      render json: { valid: false }
    end
  end

  # Vulnerable: Username validation
  def validate_username
    username = params[:username]

    # Evil regex: nested quantifiers
    pattern = /^(a+)+$/

    if username =~ pattern
      render json: { valid: true }
    else
      render json: { valid: false }
    end
  end
end
```

### Exploitation

**Rails 5 (Vulnerable)**:
```bash
# This hangs the server indefinitely
curl -X POST http://localhost:3000/users/validate_username \
  -d "username=aaaaaaaaaaaaaaaaaaaaaaaaaaaa!"

# Server thread consumed, no response
```

**Rails 8 (Protected)**:
```bash
# This returns an error after 1 second
curl -X POST http://localhost:3000/users/validate_username \
  -d "username=aaaaaaaaaaaaaaaaaaaaaaaaaaaa!"

# Response after 1 second:
# {"error": "Invalid input"}
```

## How to Fix ReDoS Vulnerabilities

### 1. Simplify Regular Expressions

**Bad** (Vulnerable):
```ruby
/(a+)+$/
/(a*)*$/
/(a|a)*$/
```

**Good** (Not Vulnerable):
```ruby
/a+$/
/a*$/
/a+$/
```

### 2. Use Possessive Quantifiers (Ruby 3.2+)

```ruby
# Vulnerable
/^(a+)+$/

# Protected with possessive quantifier
/^(a++)$/

# Or atomic grouping
/^(?>a+)$/
```

### 3. Avoid Complex Email Regex

**Bad**:
```ruby
/^([a-zA-Z0-9_\-\.]+)@((\[[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.)|(([a-zA-Z0-9\-]+\.)+))([a-zA-Z]{2,4}|[0-9]{1,3})(\]?)$/
```

**Good** (Use Ruby's URI module):
```ruby
def valid_email?(email)
  email =~ URI::MailTo::EMAIL_REGEXP
end
```

Or use a gem:
```ruby
# Use email_validator gem
validates :email, email: true
```

### 4. Handle Timeout Errors Gracefully

```ruby
def process_user_input
  input = params[:input]

  begin
    if input =~ some_pattern
      # Process valid input
    else
      # Handle invalid input
    end
  rescue Regexp::TimeoutError => e
    Rails.logger.warn "Regex timeout for input: #{input[0..50]}..."
    render json: { error: "Invalid input format" }, status: :bad_request
  end
end
```

### 5. Test Your Regexes

Use tools to detect vulnerable patterns:
- [regex101.com](https://regex101.com/) - Shows step count
- [redos-detector](https://github.com/jagracey/RegEx-DoS) - Scans for vulnerabilities
- RuboCop with [performance cops](https://github.com/rubocop/rubocop-performance)

```bash
# Install regex checker
gem install ruby-prof

# Profile your regex
ruby -rruby-prof -e "
  result = RubyProf.profile do
    'aaaaaaaaaaaaaaaaaaaaaaaaaaaa!' =~ /^(a+)+$/
  end
  RubyProf::FlatPrinter.new(result).print(STDOUT)
"
```

## Detection in Logs

Rails 8 logs `Regexp::TimeoutError` exceptions. Monitor for patterns:

```ruby
# config/initializers/redos_monitoring.rb
Rails.application.config.middleware.use(
  Rack::Attack
)

ActiveSupport::Notifications.subscribe("process_action.action_controller") do |*args|
  event = ActiveSupport::Notifications::Event.new(*args)

  if event.payload[:exception]&.first == "Regexp::TimeoutError"
    Rails.logger.error "[SECURITY] Possible ReDoS attack detected"
    Rails.logger.error "Controller: #{event.payload[:controller]}"
    Rails.logger.error "Action: #{event.payload[:action]}"
    Rails.logger.error "Params: #{event.payload[:params]}"

    # Alert security team
    SecurityNotifier.alert_redos_attempt(event.payload)
  end
end
```

## Real-World Impact

### Example: Stack Overflow (2016)

Stack Overflow experienced a 34-minute outage due to ReDoS in a regex validating post titles:
```regex
^[\s\u200c]+|[\s\u200c]+$
```

A malicious post with 20,000 whitespace characters caused catastrophic backtracking.

### Example: Cloudflare (2019)

Cloudflare suffered a global outage from ReDoS in their WAF:
```regex
.*.*=.*
```

This pattern caused CPU exhaustion across their edge servers.

## Mitigation Summary

| Mitigation | Rails 5 | Rails 8 |
|-----------|---------|---------|
| Manual timeout handling | ✅ Required | ✅ Automatic |
| Simplify regex patterns | ✅ Required | ✅ Still recommended |
| Use built-in validators | ✅ Recommended | ✅ Recommended |
| Monitor for attacks | ✅ Required | ✅ Easier with logs |
| Test regex performance | ✅ Required | ✅ Still recommended |

## Additional Resources

- [OWASP ReDoS](https://owasp.org/www-community/attacks/Regular_expression_Denial_of_Service_-_ReDoS)
- [Rails 8.0.0 Release Notes](https://rubyonrails.org/)
- [Ruby Regexp Documentation](https://ruby-doc.org/core/Regexp.html)
- [Regex Performance Testing](https://github.com/jagracey/RegEx-DoS)

## Key Takeaways

1. ✅ **Rails 8 automatically protects** against ReDoS with 1-second timeouts
2. ✅ **Handle `Regexp::TimeoutError`** gracefully in your code
3. ✅ **Simplify complex regexes** to avoid the problem entirely
4. ✅ **Monitor logs** for potential ReDoS attacks
5. ✅ **Test regex performance** before deploying to production
6. ❌ **Don't disable `Regexp.timeout`** unless absolutely necessary

**Rails 8's automatic ReDoS protection is a significant security improvement**, but developers should still write efficient regular expressions and handle timeouts appropriately.
