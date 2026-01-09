# Creating Skills

This guide walks through creating effective skills for Claude Code.

## Quick Start

### 1. Create the Skill Directory

```bash
mkdir -p ~/.claude/skills/my-skill
```

Or within a plugin:
```bash
mkdir -p my-plugin/skills/my-skill
```

### 2. Create SKILL.md

```markdown
---
name: my-skill
description: >
  When this skill should be used. Include keywords, file patterns,
  and explicit use cases.
---

# My Skill

## When This Skill Applies

- Scenario 1
- Scenario 2

## Principles

1. **First Principle**: Explanation and example
2. **Second Principle**: Explanation and example

## Patterns

### Pattern Name
```code
Example code
```

## Anti-Patterns

### What to Avoid
Why it's problematic and what to do instead.
```

### 3. Test the Skill

In Claude Code, work on a task matching your description and verify the skill triggers.

## Skill Design

### Writing Effective Descriptions

The description determines when Claude loads the skill.

#### Include Keywords
```yaml
description: >
  Use for authentication, authorization, session management,
  JWT tokens, OAuth flows, and security middleware.
```

#### Include File Patterns
```yaml
description: >
  Triggers when editing auth/*.go, middleware/auth.go,
  or any file containing authentication logic.
```

#### Include Use Cases
```yaml
description: >
  Invoke when implementing login flows, protecting routes,
  managing user sessions, or handling tokens.
```

#### Complete Example
```yaml
description: >
  Authentication and authorization patterns for Go web services.
  Use when implementing login, session management, JWT handling,
  OAuth integration, or security middleware. Triggers when editing
  auth/*.go, middleware/auth.go, or discussing authentication design.
```

### Structuring Content

#### When This Skill Applies
Explicit list helping both Claude and readers understand scope:

```markdown
## When This Skill Applies

This skill is relevant when:
- Implementing user authentication
- Designing authorization middleware
- Handling JWT tokens
- Integrating OAuth providers
- Managing user sessions
```

#### Principles
Numbered, named principles with explanations:

```markdown
## Principles

### 1. Stateless Authentication
Prefer stateless tokens (JWT) over server-side sessions for
horizontal scaling.

**Example**:
```go
type Claims struct {
    UserID string `json:"user_id"`
    Role   string `json:"role"`
    jwt.RegisteredClaims
}
```

### 2. Defense in Depth
Layer multiple security controls.
```

#### Patterns
Concrete code examples with context:

```markdown
## Patterns

### JWT Middleware Pattern

```go
func JWTMiddleware(secret []byte) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // Extract and validate token
            token := extractToken(r)
            claims, err := validateToken(token, secret)
            if err != nil {
                http.Error(w, "Unauthorized", http.StatusUnauthorized)
                return
            }
            // Add claims to context
            ctx := context.WithValue(r.Context(), claimsKey, claims)
            next.ServeHTTP(w, r.WithContext(ctx))
        })
    }
}
```

**Usage**:
```go
router.Use(JWTMiddleware(config.JWTSecret))
```
```

#### Anti-Patterns
What to avoid with explanations:

```markdown
## Anti-Patterns

### Storing Secrets in Code

**Bad**:
```go
var jwtSecret = []byte("hardcoded-secret-key")
```

**Why**: Secrets in code end up in version control.

**Good**:
```go
var jwtSecret = []byte(os.Getenv("JWT_SECRET"))
```
```

## Adding Resources

For complex skills, add supporting files:

```
my-skill/
├── SKILL.md
├── references/
│   ├── jwt-deep-dive.md
│   └── oauth-flows.md
├── examples/
│   ├── basic-auth/
│   └── oauth-google/
└── templates/
    └── auth-middleware.go
```

Reference from SKILL.md:
```markdown
For detailed JWT implementation, see [JWT Deep Dive](references/jwt-deep-dive.md).

Template: [Auth Middleware](templates/auth-middleware.go)
```

## Testing Skills

### Verify Trigger
1. Start Claude Code in a relevant project
2. Edit a file matching your description
3. Check if the skill context appears

### Verify Content
1. Ask Claude about topics in your skill
2. Verify responses reflect skill content
3. Check that patterns are applied correctly

### Iterate
1. Adjust description if skill triggers incorrectly
2. Refine content based on usage
3. Add examples for unclear areas

## Best Practices

### Keep SKILL.md Scannable
- Use clear headings
- Number principles
- Use code blocks for patterns

### Be Specific
- Concrete examples over abstract descriptions
- Real code over pseudocode
- Actual file patterns over vague references

### Maintain Focus
- One domain per skill
- Split large skills into multiple skills
- Cross-reference related skills

### Version and Document
```yaml
---
name: my-skill
description: ...
version: 1.2.0
---

# Changelog
- 1.2.0: Added OAuth patterns
- 1.1.0: Added session management
- 1.0.0: Initial JWT patterns
```
