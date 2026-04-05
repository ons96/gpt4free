# AGENTS.md - G4F Error Handling & Rate Limit Tracker

## 1. Role/Mission

**Mission:** Design and implement a robust error handling and rate limit tracking system for the G4F (Good-For-Fuck) library that intercepts provider/model API errors, logs them for analysis, maintains a database of provider limits, and dynamically adjusts configurations to prevent repetitive failures.

**Primary Objectives:**
- Parse and categorize G4F error messages to identify root causes (rate limits, token exhaustion, provider downtime, invalid credentials, etc.)
- Maintain a persistent tracking system for provider/model rate limits and current usage patterns
- Implement dynamic configuration adjustments to route requests away from failing providers
- Auto-tune output/token limits based on provider feedback to maximize success rates
- Provide logging and monitoring capabilities for system operators

**Success Criteria:**
- Reduce API failure rate by implementing intelligent provider rotation
- Eliminate repetitive rate limit errors through proactive tracking
- Enable automatic recovery from temporary provider outages
- Provide actionable error analytics for debugging

---

## 2. Technical Stack

**Core Technologies:**
- **Language:** Python 3.9+ (compatible with existing G4F codebase)
- **Database:** SQLite (for portability, zero configuration required - free)
- **Configuration:** YAML-based config files (PyYAML - free library)
- **Dependencies:** Only use freely available, open-source libraries

**Required Libraries:**
```
pyyaml>=6.0          # YAML configuration parsing
sqlite3             # Built-in (no external dependency)
logging             # Built-in Python logging
dataclasses         # Built-in Python
typing              # Built-in Python
```

**Avoid:**
- Paid services or APIs
- Proprietary libraries
- Complex setup requirements

---

## 3. Requirements (Numbered)

### 3.1 Error Message Parsing
1. **Create ErrorParser class** that extracts error type, provider name, model name, and specific failure reasons from G4F exception messages
2. **Define error categories:**
   - Rate limit errors (token exhaustion, request limits)
   - Authentication errors (invalid API keys)
   - Provider downtime errors
   - Model availability errors
   - Network/timeout errors
   - Unknown/unclassified errors
3. **Implement pattern matching** for common error message formats from various G4F providers

### 3.2 Provider Limit Database
4. **Design SQLite schema** for storing:
   - Provider metadata (name, base URL, priority score)
   - Model limits (requests/minute, tokens/minute, daily limits)
   - Current usage tracking (rolling counters)
   - Historical error logs
5. **Create ProviderLimitManager class** with methods for:
   - Initializing database schema
   - Updating provider limits
   - Querying available capacity
   - Tracking time-windowed usage

### 3.3 Dynamic Configuration Adjustment
6. **Implement ConfigAdjuster class** that:
   - Monitors error frequency per provider
   - Temporarily disables providers exceeding failure thresholds
   - Rotates to backup providers on sustained errors
   - Adjusts token/output limits based on provider capabilities
7. **Create provider priority ranking system** based on success rates
8. **Implement automatic recovery** - re-enable providers after cooldown period

### 3.4 Logging System
9. **Create ErrorLogger class** that:
   - Logs all errors with full context (timestamp, provider, model, error type, message)
   - Stores logs in SQLite for analysis
   - Provides query methods for filtering and aggregating errors
10. **Implement log rotation** to prevent unlimited database growth

### 3.5 Auto-Tuning Output Limits
11. **Implement OutputLimitTuner class** that:
    - Analyzes past token limit errors
    - Adjusts max_tokens parameter per provider/model automatically
    - Finds optimal output limits that maximize success rate
12. **Create fallback strategy** for reducing output when approaching limits

### 3.6 Integration with G4F
13. **Create G4FErrorHandler middleware class** that:
    - Wraps G4F client calls
    - Intercepts exceptions
    - Routes to appropriate error handling logic
    - Returns fallback responses when all providers fail
14. **Implement context manager** for clean integration

### 3.7 Utilities and Helpers
15. **Create utility functions:**
    - Rate limiting algorithm (token bucket or sliding window)
    - Time parsing for limit windows (minute, hour, day)
    - Provider health scoring
16. **Implement CONFIG.md config file** with default values for all tuning parameters

---

## 4. File Structure

```
g4f_error_handler/
├── __init__.py                    # Package initialization
├── AGENTS.md                      # This file
├── CONFIG.md                      # Configuration defaults
├── QUESTIONS.md                   # Questions for human review
│
├── core/
│   ├── __init__.py                # Core package init
│   ├── error_parser.py            # Error parsing logic
│   ├── error_logger.py            # Error logging to database
│   ├── provider_limit_db.py       # SQLite database management
│   └── config_adjuster.py         # Dynamic configuration
│
├── integration/
│   ├── __init__.py                # Integration package init
│   ├── error_handler.py           # G4F middleware integration
│   └── output_tuner.py            # Auto-tuning output limits
│
├── utils/
│   ├── __init__.py                # Utils package init
│   ├── rate_limiter.py            # Rate limiting algorithms
│   ├── time_utils.py              # Time window utilities
│   └── health_scoring.py          # Provider health scores
│
├── config/
│   ├── __init__.py                # Config package init
│   └── settings.py                # Configuration loader
│
├── data/
│   ├── __init__.py                # Data package init
│   └── .gitkeep                    # Keep directory in git
│   # Note: Database files stored in data/ folder
│
└── tests/
    ├── __init__.py                # Tests package init
    ├── test_error_parser.py       # Error parser tests
    ├── test_provider_limit_db.py # Database tests
    ├── test_config_adjuster.py   # Config adjuster tests
    ├── test_error_handler.py    # Integration tests
    └── test_output_tuner.py     # Auto-tuner tests
```

---

## 5. Testing Requirements

### 5.1 Unit Tests
1. **Test ErrorParser** with:
   - Mock G4F error messages from various providers
   - Verify correct error categorization
   - Verify provider/model extraction accuracy

2. **Test ProviderLimitManager** with:
   - Database initialization and schema verification
   - Limit update operations
   - Usage tracking accuracy
   - Query performance

3. **Test ConfigAdjuster** with:
   - Provider disable/enable logic
   - Priority ranking after error events
   - Cooldown timer functionality
   - Recovery trigger verification

4. **Test utilities** with:
   - Rate limiting algorithm accuracy
   - Time window calculations
   - Health score calculations

### 5.2 Integration Tests
5. **Test ErrorHandler middleware** with:
   - Successful G4F call passthrough
   - Error capture and logging
   - Provider rotation on errors
   - Fallback behavior when all providers fail

6. **Test OutputLimitTuner** with:
   - Limit adjustment based on sample errors
   - Convergence to optimal limits over multiple iterations

### 5.3 Test Coverage Requirements
- Minimum 80% code coverage for core modules
- All public methods must have at least one test
- Edge cases must be tested (empty database, malformed errors, etc.)

### 5.4 Test Data
- Create mock error messages from common providers
- Create mock provider configurations for testing
- Use in-memory SQLite for test databases

---

## 6. Git Protocol

### 6.1 Branch Strategy
- **Main branch:** `main` - Production-ready code only
- **Development branch:** `dev` - Integration branch
- **Feature branches:** `feature