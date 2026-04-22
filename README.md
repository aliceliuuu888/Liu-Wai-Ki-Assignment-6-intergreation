# Security & Ethics Integration – AI Agent Guardrails

## System Overview
This project implements three layers of security for an AI agent system: input validation, rate limiting, and ethical content filtering. All components are integrated into a callable workflow that executes checks before and after model execution.

## Threat Model
- **Injection Attacks**: User input containing scripts or dangerous characters.
- **Abuse & DoS**: High-frequency requests from a single user exhausting resources.
- **Harmful Content**: Violence, hate speech, harassment, self-harm, or illegal content.
- **Privacy Leakage**: Not covered in this demo; future work should add PII detection.

## Security Measures Implemented

### 1. Input Validation (`InputValidator`)
- Length limits (default 1000 characters)
- Disallow control characters
- Regex pattern matching for dangerous patterns (e.g., `<script>`, `javascript:`)
- Automatic HTML escaping sanitization

### 2. Rate Limiting (`RateLimiter`)
- Sliding window counter per user ID
- Configurable request limit and time window (default: 10 requests / 60 seconds)
- Returns remaining quota and wait time when limit exceeded

### 3. Ethical Guardrails (`EthicalGuard`)
- Detects 5 harmful categories: violence, hate speech, harassment, self-harm, illegal
- Dual filtering: before request and after response
- Automatically logs flagged content to `flagged_content.log` for review

## How to Use
```python
from security import InputValidator, RateLimiter, EthicalGuard

validator = InputValidator()
rate_limiter = RateLimiter()
guard = EthicalGuard()

# In your workflow:
is_valid, msg = validator.validate(user_input)
allowed, msg = rate_limiter.is_allowed(user_id)
safe, reason = guard.filter_request(user_input)