## Content
- Use ruby to implement basic login.
User will be enter: email + password
Then display in terminal

## Confirmed Requirements

### Input
- Email: prompt user to enter, validate format (must contain `@`)
- Password: hidden when typing (`*****`), minimum length 8 characters

### Output
- Echo back the raw input (e.g., `Email: foo@bar.com, Password: 123`)

### Validation Rules
- Email must contain `@`
- Password must be at least 8 characters

### Implementation
- **Approach:** A - Simple single-file script
- **File:** `login.rb` (project root)
- **Dependencies:** `io/console` (stdlib, for password masking)

### Acceptance Criteria
- [ ] User is prompted to enter email
- [ ] Email is validated (must contain `@`), show error if invalid
- [ ] User is prompted to enter password (input hidden)
- [ ] Password is validated (min 8 chars), show error if invalid
- [ ] On success, display email and password in terminal

