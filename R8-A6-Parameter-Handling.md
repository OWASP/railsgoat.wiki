# A6 - Rails 8 Enhanced Parameter Handling with params.expect()

Rails 8 introduces a new `params.expect()` method that provides more explicit and strict parameter handling compared to the traditional `params.permit()` approach.

## What's New in Rails 8

### The params.expect() Method

```ruby
# Rails 8 - New params.expect()
def user_params
  params.expect(user: [:email, :first_name, :last_name])
end
```

**Compared to**:

```ruby
# Rails 5 - Traditional params.permit()
def user_params
  params.require(:user).permit(:email, :first_name, :last_name)
end
```

## Why params.expect() Matters

### 1. More Explicit Structure

`params.expect()` makes the expected parameter structure more obvious:

```ruby
# Expects nested structure
params.expect(user: [:name, :email, address: [:street, :city]])

# Equivalent to (but clearer than):
params.require(:user).permit(:name, :email, address: [:street, :city])
```

### 2. Better Error Messages

When parameter structure doesn't match:

**Rails 5 (params.require/permit)**:
```ruby
params.require(:user).permit(:email)
# ActionController::ParameterMissing: param is missing or the value is empty: user
```

**Rails 8 (params.expect)**:
```ruby
params.expect(user: [:email])
# ActionController::ParameterMissing with clearer context about what was expected
```

### 3. Cleaner Syntax

```ruby
# Rails 5 - Multiple steps
def update
  user_params = params.require(:user).permit(:name, :email)
  @user.update(user_params)
end

# Rails 8 - More concise
def update
  @user.update(params.expect(user: [:name, :email]))
end
```

## Does params.expect() Fix Mass Assignment?

**Short Answer: No** - Both `params.permit()` and `params.expect()` can be misused to create mass assignment vulnerabilities.

### Mass Assignment Vulnerability

**The Problem**:
```ruby
# app/models/user.rb
class User < ApplicationRecord
  # Has an 'admin' boolean column
end
```

**Vulnerable Controller (Both Rails 5 and 8)**:

```ruby
# Rails 5 - VULNERABLE
def update
  @user.update(params.require(:user).permit(:name, :email, :admin))
  #                                                          ^^^^^^
  #                                                     Still vulnerable!
end

# Rails 8 - STILL VULNERABLE
def update
  @user.update(params.expect(user: [:name, :email, :admin]))
  #                                                 ^^^^^
  #                                            Still vulnerable!
end
```

**Attack**:
```bash
curl -X PATCH http://localhost:3000/users/5 \
  -d "user[name]=Attacker" \
  -d "user[email]=attacker@evil.com" \
  -d "user[admin]=true"  # ← Escalates to admin!
```

**The Issue**: Both methods only filter parameters; they don't prevent developers from permitting dangerous attributes.

## RailsGoat Mass Assignment Example

### Vulnerable Code (Works in Both Rails 5 and 8)

```ruby
# app/controllers/users_controller.rb
class UsersController < ApplicationController
  def update
    user = User.where("id = '#{params[:user][:id]}'")[0]  # SQL injection too!

    if user
      # ❌ Permits all user params including sensitive fields
      user.update_attributes(user_params)
      # ...
    end
  end

  private

  def user_params
    # Rails 5 version - VULNERABLE
    params.require(:user).permit!  # ← permits EVERYTHING

    # Rails 8 equivalent - STILL VULNERABLE
    # params.expect(user: [
    #   :id, :email, :first_name, :last_name,
    #   :admin, :password, :auth_token  # ← Including dangerous fields
    # ])
  end
end
```

**Exploitation**:
```bash
# Escalate privileges
curl -X POST http://localhost:3000/users/5 \
  -d "user[id]=5" \
  -d "user[admin]=true" \
  -d "user[auth_token]=stolen_token"
```

## Secure Parameter Handling

### Best Practice: Explicit Allow-List

**Rails 5 (Secure)**:
```ruby
def user_params
  params.require(:user).permit(:first_name, :last_name, :email)
  # ✅ Only safe attributes permitted
  # ✅ 'admin', 'password', etc. are NOT included
end
```

**Rails 8 (Secure)**:
```ruby
def user_params
  params.expect(user: [:first_name, :last_name, :email])
  # ✅ Only safe attributes expected
  # ✅ 'admin', 'password', etc. are NOT included
end
```

### Best Practice: Handle Admin Separately

```ruby
class UsersController < ApplicationController
  def update
    @user.update(user_params)

    # ✅ Handle admin promotion separately with authorization check
    if params[:user][:admin] && current_user.admin?
      @user.update(admin: params[:user][:admin])
    end
  end

  private

  def user_params
    # Never permit admin in general params
    params.expect(user: [:first_name, :last_name, :email])
  end
end
```

### Best Practice: Use Authorization Framework

```ruby
# Use Pundit or CanCanCan
class UsersController < ApplicationController
  def update
    @user = User.find(params[:id])
    authorize @user  # ✅ Check if current_user can update @user

    # ✅ Pundit automatically filters params based on policy
    @user.update(permitted_attributes(@user))
  end
end

# app/policies/user_policy.rb
class UserPolicy < ApplicationPolicy
  def permitted_attributes
    if user.admin?
      [:first_name, :last_name, :email, :admin]
    else
      [:first_name, :last_name, :email]
    end
  end
end
```

## params.expect() vs params.permit() Comparison

| Feature | params.permit() | params.expect() |
|---------|----------------|-----------------|
| **Syntax** | `.require().permit()` | `.expect()` |
| **Introduced** | Rails 4 | Rails 8 |
| **Structure** | Two-step (require, then permit) | Single method |
| **Readability** | Good | Better (more explicit) |
| **Error Messages** | Basic | Enhanced |
| **Mass Assignment Protection** | ❌ Only if used correctly | ❌ Only if used correctly |
| **Prevents `.permit!`** | No | More obvious when all params are listed |

## Real-World Mass Assignment Examples

### Example 1: GitHub (2012)

**What Happened**:
- GitHub allowed mass assignment of `public_key[key]` parameter
- Attacker added their SSH key to any repository
- Could push malicious code to Rails framework repository

**Vulnerability**:
```ruby
# Vulnerable code (simplified)
def create
  @public_key = current_user.public_keys.create(params[:public_key])
  #                                             ^^^^^^^^^^^^^^^^^^^^
  #                                        Permitted all attributes!
end
```

### Example 2: Evernote-like App

**Scenario**: Note-sharing application

**Vulnerable Code**:
```ruby
class NotesController < ApplicationController
  def update
    @note = Note.find(params[:id])
    @note.update(note_params)
  end

  private

  def note_params
    # ❌ Permits owner_id
    params.require(:note).permit(:title, :content, :owner_id)
  end
end
```

**Attack**:
```bash
# Steal someone else's note
curl -X PATCH http://app.com/notes/123 \
  -d "note[owner_id]=999"  # ← Attacker's ID

# Note now belongs to attacker!
```

## Demonstrating Mass Assignment in RailsGoat

### Adding a Mass Assignment Tutorial

You could add a new vulnerable endpoint to RailsGoat:

```ruby
# app/controllers/users_controller.rb
class UsersController < ApplicationController
  # Vulnerable: Allows admin escalation
  def promote
    @user = User.find(params[:id])

    # ❌ Rails 5 - Dangerous permit!
    # @user.update(params.require(:user).permit!)

    # ❌ Rails 8 - Still dangerous if admin is included
    @user.update(params.expect(user: [
      :first_name,
      :last_name,
      :email,
      :admin  # ← Should NOT be here!
    ]))

    redirect_to @user
  end
end
```

**Tutorial Content**:
1. Show how attacker sets `user[admin]=true`
2. Demonstrate privilege escalation
3. Show proper fix with authorization check
4. Compare Rails 5 and Rails 8 approaches

## When params.expect() Helps

While it doesn't prevent mass assignment, `params.expect()` provides some benefits:

### 1. More Obvious Intent

```ruby
# Less clear
params.permit!  # ← What does this permit? Everything!

# More clear
params.expect(user: [
  :id,
  :email,
  :admin,  # ← More obvious that admin is being permitted (red flag!)
  # ... 50 more attributes
])
```

### 2. Better Code Reviews

Explicit parameter lists make dangerous permissions more visible:

```ruby
# Pull request diff
+ params.expect(user: [
+   :first_name,
+   :last_name,
+   :email,
+   :admin  # ← Reviewer notices: "Wait, why are we permitting admin?"
+ ])
```

### 3. Documentation

```ruby
# The params.expect() call documents the expected structure
def create_payment
  params.expect(
    payment: [
      :amount,
      :currency,
      :customer_id,
      :card_token
    ]
  )
  # Structure is self-documenting
end
```

## API Data Exposure (Remains an Issue)

Both Rails 5 and Rails 8 have the same issue with API responses:

### Vulnerable API (Both Versions)

```ruby
# app/controllers/api/v1/users_controller.rb
class Api::V1::UsersController < ApplicationController
  def show
    @user = User.find(params[:id])
    render json: @user  # ❌ Returns ALL attributes
  end
end
```

**Response**:
```json
{
  "id": 5,
  "email": "user@test.com",
  "first_name": "Test",
  "last_name": "User",
  "password": "5f4dcc3b5aa765d61d8327deb882cf99",  ← Exposed!
  "admin": false,                                    ← Exposed!
  "auth_token": "secret_token_12345",               ← Exposed!
  "created_at": "2024-01-01T00:00:00Z"
}
```

### Secure API (Both Versions)

**Option 1: Override as_json**
```ruby
# app/models/user.rb
class User < ApplicationRecord
  def as_json(options = {})
    super(only: [:id, :email, :first_name, :last_name])
  end
end
```

**Option 2: Use Serializers (Rails 5 & 8)**
```ruby
# app/serializers/user_serializer.rb
class UserSerializer < ActiveModel::Serializer
  attributes :id, :email, :first_name, :last_name
end

# Controller
render json: @user, serializer: UserSerializer
```

**Option 3: Explicit Keys (Rails 8)**
```ruby
render json: {
  id: @user.id,
  email: @user.email,
  first_name: @user.first_name,
  last_name: @user.last_name
}
```

## Testing Parameter Security

### Test 1: Mass Assignment Protection

```ruby
# test/controllers/users_controller_test.rb
test "should not allow admin escalation via mass assignment" do
  user = users(:regular_user)
  assert_not user.admin?

  patch user_url(user), params: {
    user: {
      first_name: "Hacker",
      admin: true  # Attempt to escalate
    }
  }

  user.reload
  assert_not user.admin?, "Admin should not be assignable via params"
end
```

### Test 2: API Data Exposure

```ruby
# test/controllers/api/v1/users_controller_test.rb
test "should not expose sensitive attributes in API" do
  user = users(:one)
  get api_v1_user_url(user), as: :json

  json_response = JSON.parse(response.body)

  # ✅ Should include these
  assert json_response.key?("id")
  assert json_response.key?("email")

  # ❌ Should NOT include these
  assert_not json_response.key?("password")
  assert_not json_response.key?("password_digest")
  assert_not json_response.key?("auth_token")
end
```

## Key Takeaways

1. ✅ **params.expect() is more explicit** than params.permit()
2. ❌ **Both can be misused** for mass assignment vulnerabilities
3. ✅ **Always use allow-lists** (never permit dangerous attributes)
4. ✅ **Separate admin operations** with authorization checks
5. ✅ **Override as_json** or use serializers for APIs
6. ✅ **Review parameter permits** in code reviews
7. ✅ **Test for mass assignment** vulnerabilities

**Bottom Line**: `params.expect()` makes intent clearer and code more maintainable, but doesn't automatically prevent mass assignment or data exposure vulnerabilities. Secure parameter handling still requires careful developer attention in both Rails 5 and Rails 8.

## Additional Resources

- [Rails Strong Parameters Guide](https://guides.rubyonrails.org/action_controller_overview.html#strong-parameters)
- [OWASP Mass Assignment](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html)
- [Pundit Authorization](https://github.com/varvet/pundit)
- [CanCanCan Authorization](https://github.com/CanCanCommunity/cancancan)
- [ActiveModel Serializers](https://github.com/rails-api/active_model_serializers)
