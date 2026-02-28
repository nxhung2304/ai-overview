# Issue #1 - Add basic login

## Raw Issue Content

**Title:** Add basic login
**State:** OPEN
**Author:** nxhung2304
**Assignees:** nxhung2304

### Content
Use ruby to implement basic login.
User will be enter: email + password
Then display in terminal

---

## Mentor Analysis

### Overview
A Ruby CLI script where the user types their email and password, and the program displays them in the terminal. Simple scope — no auth, no DB, just input/output.

---

### Approaches

#### Option A — Plain `gets` for both fields
```ruby
print "Email: "
email = gets.chomp

print "Password: "
password = gets.chomp

puts "Email: #{email}"
puts "Password: #{password}"
```

| | |
|---|---|
| **Strength** | Simplest possible implementation, zero dependencies |
| **Weakness** | Password is visible while typing — bad UX and habit |

---

#### Option B — `io/console` for masked password ✅ Recommended
```ruby
require 'io/console'

print "Email: "
email = gets.chomp

print "Password: "
password = $stdin.noecho(&:gets).chomp
puts

puts "Email: #{email}"
puts "Password: #{password}"
```

| | |
|---|---|
| **Strength** | Hides password input (standard practice), no gems needed — `io/console` is Ruby stdlib |
| **Weakness** | Slightly more code, `noecho` won't mask in non-TTY environments (e.g., piped input) |

---

#### Option C — Basic email format validation (optional)
```ruby
unless email.match?(/\A[\w+\-.]+@[a-z\d\-.]+\.[a-z]+\z/i)
  puts "Invalid email format"
  exit 1
end
```

| | |
|---|---|
| **Strength** | More realistic — even basic login forms validate format |
| **Weakness** | Out of scope if the issue strictly says "just display" |

---

### Recommendation
Go with **Option B** as the base. It's still minimal (1 file, stdlib only) but demonstrates good instinct about password handling.

### File Structure
```
login.rb        # Main script
```

### Decisions
1. **Invalid email** → loop until a valid format is entered
2. **Password minimum length** → 8 characters (re-prompt if too short)
3. **Scope** → standalone script

---

## Final Implementation Plan

### Behavior
- Prompt for email, validate format in a loop until valid
- Prompt for password (masked), validate minimum 8 chars in a loop until valid
- Display both in terminal

### Flow
```
[Start]
  |
  v
[Prompt email] <─────────────┐
  |                           |
  v                           |
[Valid format?] ── No ────────┘
  |
  Yes
  v
[Prompt password (masked)] <─────────────┐
  |                                       |
  v                                       |
[>= 8 chars?] ── No ─────────────────────┘
  |
  Yes
  v
[Display email + password]
  |
[End]
```

### Final Code Sketch
```ruby
require 'io/console'

def valid_email?(email)
  email.match?(/\A[\w+\-.]+@[a-z\d\-.]+\.[a-z]+\z/i)
end

loop do
  print "Email: "
  email = gets.chomp
  break if valid_email?(email)
  puts "Invalid email format, please try again."
end

loop do
  print "Password: "
  password = $stdin.noecho(&:gets).chomp
  puts
  if password.length >= 8
    puts "\nEmail: #{email}"
    puts "Password: #{password}"
    break
  end
  puts "Password must be at least 8 characters."
end
```

### File Structure
```
login.rb        # Main standalone script
```
