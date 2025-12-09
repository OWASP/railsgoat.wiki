# Description

The `send` method is a Ruby metaprogramming feature that allows you to dynamically invoke any method on an object by passing the method name as a parameter. For example, `user.send(:email)` is equivalent to `user.email`.

**The Security Risk:** When user-supplied input is passed to `send`, an attacker can invoke **any method** on the target object, including private methods, setters, and dangerous system methods. This can lead to:
- Unauthorized data access or modification
- Privilege escalation
- Authentication bypass
- Arbitrary code execution

# How Send Works

```ruby
user = User.find(1)

# Normal method call
user.email  # => "user@example.com"

# Using send (equivalent)
user.send(:email)  # => "user@example.com"

# Send can call private methods too
user.send(:some_private_method)  # This works!

# Send with arguments
user.send(:update, email: "hacker@evil.com")
```

# Dangerous Patterns

## Pattern 1: Direct User Input to Send

```ruby
# DANGEROUS: User controls method name
def get_user_attribute
  user = current_user
  attribute = params[:attribute]  # User input: "email", "password_digest", etc.
  user.send(attribute)
end
```

**Attack:** An attacker can access any attribute, including sensitive ones:
- `?attribute=password_digest` - Access password hash
- `?attribute=authentication_token` - Steal session tokens
- `?attribute=admin` - Check admin status

## Pattern 2: Dynamic Setter Methods

```ruby
# DANGEROUS: User controls which field to update
def update_profile
  user = current_user
  field = params[:field]  # User input
  value = params[:value]
  user.send("#{field}=", value)
  user.save
end
```

**Attack:** An attacker can modify any attribute:
- `?field=admin&value=true` - Grant admin privileges
- `?field=email&value=attacker@evil.com` - Hijack account
- `?field=role&value=superuser` - Privilege escalation

## Pattern 3: Dynamic Method Routing

```ruby
# DANGEROUS: User controls which method to execute
def perform_action
  action = params[:action]  # User input
  result = self.send(action)
  render json: result
end

private

def sensitive_internal_method
  # This should never be called externally
  system("rm -rf /")
end
```

**Attack:** An attacker can call any method, including private ones:
- `?action=sensitive_internal_method` - Call private methods
- `?action=system&command=malicious_code` - If system methods are accessible

# Real-World Example

Consider this vulnerable code in a Rails controller:

```ruby
class UsersController < ApplicationController
  def show_attribute
    @user = User.find(params[:id])

    # VULNERABLE: User controls method name
    @attribute_value = @user.send(params[:attr])

    render json: { value: @attribute_value }
  end
end
```

## Attack Scenarios

### Attack 1: Access Sensitive Data
```
GET /users/5/show_attribute?attr=password_digest
# Returns the password hash
```

### Attack 2: Call Dangerous Methods
```
GET /users/5/show_attribute?attr=destroy
# Deletes the user record
```

### Attack 3: Call Private Methods
```
GET /users/5/show_attribute?attr=generate_reset_token
# Calls a private method that shouldn't be externally accessible
```

# Solution

## Insecure Code (Using Send with User Input)

```ruby
def show_attribute
  @user = User.find(params[:id])
  @attribute_value = @user.send(params[:attr])
  render json: { value: @attribute_value }
end
```

## Secure Code (Whitelist Approach)

```ruby
def show_attribute
  @user = User.find(params[:id])

  # Whitelist of allowed attributes
  ALLOWED_ATTRIBUTES = %w[name email created_at updated_at].freeze

  # Validate user input
  unless ALLOWED_ATTRIBUTES.include?(params[:attr])
    render json: { error: "Invalid attribute" }, status: :bad_request
    return
  end

  # Safe: Only whitelisted attributes can be accessed
  @attribute_value = @user.send(params[:attr])
  render json: { value: @attribute_value }
end
```

## Even Better: Avoid Send Entirely

```ruby
def show_attribute
  @user = User.find(params[:id])

  # Use a hash mapping instead of send
  attributes = {
    'name' => @user.name,
    'email' => @user.email,
    'created_at' => @user.created_at,
    'updated_at' => @user.updated_at
  }

  if attributes.key?(params[:attr])
    render json: { value: attributes[params[:attr]] }
  else
    render json: { error: "Invalid attribute" }, status: :bad_request
  end
end
```

# Public Send Alternative

Ruby provides `public_send` which only calls public methods:

```ruby
# send can call private methods
user.send(:private_method)  # Works

# public_send raises an error for private methods
user.public_send(:private_method)  # NoMethodError

# However, public_send is still dangerous with user input!
user.public_send(params[:method])  # Still allows any public method
```

**Important:** `public_send` is **NOT** a security solution. It only prevents calling private methods, but attackers can still:
- Call any public method (destroy, update, etc.)
- Access public attributes
- Trigger dangerous public methods

Always use a whitelist, regardless of `send` or `public_send`.

# Best Practices

## 1. Never Pass User Input Directly to Send

```ruby
# NEVER DO THIS
object.send(params[:method])
object.send("#{params[:attr]}=", value)
```

## 2. Use Whitelists

```ruby
# Good: Whitelist allowed methods
ALLOWED_METHODS = %w[name email created_at].freeze

if ALLOWED_METHODS.include?(params[:method])
  object.send(params[:method])
end
```

## 3. Avoid Send When Possible

```ruby
# Instead of this:
value = object.send(params[:attr])

# Use a hash:
ALLOWED_ATTRS = {
  'name' => object.name,
  'email' => object.email
}
value = ALLOWED_ATTRS[params[:attr]]
```

## 4. Use Strong Parameters in Rails

Rails' strong parameters provide built-in protection:

```ruby
# Good: Use strong parameters
def user_params
  params.require(:user).permit(:name, :email)
end

# The framework handles validation
@user.update(user_params)
```

## 5. Consider respond_to? for Validation

```ruby
# Check if method exists and is safe
if object.respond_to?(method_name) && ALLOWED_METHODS.include?(method_name)
  object.send(method_name)
end
```

# Why Send Is Dangerous

1. **Bypasses Access Controls:** Can call private and protected methods
2. **Unpredictable Behavior:** User can call methods you never intended
3. **Data Exposure:** Can access any attribute, including sensitive ones
4. **Privilege Escalation:** Can modify critical attributes like `admin`, `role`
5. **Destruction:** Can call `destroy`, `delete`, or other destructive methods

# Comparison: Send vs Constantize

Both are metaprogramming features that become dangerous with user input:

| Feature | Risk | Attack Surface |
|---------|------|----------------|
| `constantize` | Instantiate any class | Class instantiation, code execution |
| `send` | Call any method | Method invocation, data access/modification |

Both require the same defense: **Whitelist validation of user input**

# Hint

When building APIs or dynamic interfaces, ask yourself:
- Why does the user need to specify which method to call?
- Can I use a fixed set of endpoints instead?
- What's the worst method an attacker could call?
- Am I exposing methods I didn't intend to?

Remember: **Metaprogramming is powerful, but power requires responsibility.**
