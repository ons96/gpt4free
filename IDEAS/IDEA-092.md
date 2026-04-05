# AGENTS.md

## G4F Rate Limit Error Handler

---

## 1. Role/Mission

You are an autonomous software agent tasked with implementing a **G4F Rate Limit Error Handler** system. Your mission is to create a robust error handling pipeline that:

- **Logs and parses G4F API errors** to identify rate limit violations and other failure modes
- **Tracks token and request limits** per provider and model combination
- **Dynamically adjusts model rankings** based on real-time performance and availability
- **Constrains LLM output** to prevent exceeding rate limits and token caps
- **Operates autonomously** using only free resources, making intelligent decisions without human intervention
- **Documents all questions** in QUESTIONS.md when clarification is needed

The ultimate goal is to create a self-healing system that maximizes LLM query success rates while respecting provider constraints.

---

## 2. Technical Stack

### Core Technologies
- **Language**: Python 3.10+
- **Error Logging**: Python `logging` module with structured JSON output
- **Configuration**: YAML-based config files (no external paid services)
- **Data Storage**: JSON files for local persistence (tracks rate limits, rankings)
- **Date/Time**: Python `datetime` and `time` modules

### Dependencies (Free/Python ecosystem only)
- `pyyaml` - Configuration file handling
- `requests` - HTTP client for API interactions (if needed)
- `python-dateutil` - Extended date parsing

### Testing
- `pytest` - Unit and integration testing
- `pytest-mock` - Mocking external calls

---

## 3. Requirements (Numbered)

### 3.1 Error Logging System
- 3.1.1 Create a logger that captures G4F API responses including HTTP status codes, error messages, and timestamps
- 3.1.2 Implement error classification: `rate_limit`, `timeout`, `authentication`, `server_error`, `unknown`
- 3.1.3 Log format must be JSON for easy parsing: `{"timestamp": "...", "error_type": "...", "provider": "...", "model": "...", "details": "..."}`
- 3.1.4 Write logs to both file (`error_logs.json`) and console for debugging
- 3.1.5 Implement log rotation: keep last 1000 entries, auto-cleanup old entries

### 3.2 Rate Limit Tracking
- 3.2.1 Track per-provider and per-model rate limits using a local JSON database (`rate_limits.json`)
- 3.2.2 Store: `requests_per_minute`, `tokens_per_minute`, `current_usage`, `reset_time`
- 3.2.3 Implement sliding window algorithm for accurate limit tracking
- 3.2.4 Auto-detect rate limit headers from API responses (X-RateLimit-* headers)
- 3.2.5 Provide helper functions: `check_limit(provider, model)`, `increment_usage(provider, model, tokens)`, `reset_if_needed(provider, model)`

### 3.3 Dynamic Model Ranking
- 3.3.1 Maintain a ranked list of available models in `model_rankings.json`
- 3.3.2 Ranking factors: success rate (weight: 40%), latency (weight: 30%), rate limit availability (weight: 30%)
- 3.3.2 Implement `update_rankings()` function that recalculates scores based on historical performance
- 3.3.3 Expose `get_best_model()` that returns highest-ranked available model
- 3.3.4 Fallback chain: primary → secondary → tertiary model selection
- 3.3.5 Penalize models that hit rate limits frequently (increase "cost" score)

### 3.4 LLM Output Constraints
- 3.4.1 Implement `constrain_output(max_tokens, max_lines, behavior_config)` function
- 3.4.2 Behavior configuration options:
  - `max_tokens`: hard limit on response tokens
  - `max_lines`: max number of lines in response
  - `summary_mode`: truncate/summarize if exceeding limits
  - `graceful_degradation`: return partial response with warning
- 3.4.3 Pre-query estimation: estimate tokens before sending to API
- 3.4.4 Post-query validation: verify response doesn't exceed limits
- 3.4.5 Implement prompt template modification to enforce constraints

### 3.5 Main Integration
- 3.5.1 Create `ErrorHandler` class as the main facade
- 3.5.2 Implement `execute_query(prompt, config)` that:
  - Selects best model via rankings
  - Checks rate limits before query
  - Constrains output configuration
  - Executes query (simulated/mock for testing)
  - Processes response: logs errors, updates tracking
  - Returns result or fallback
- 3.5.3 Configuration loading from `config.yaml`
- 3.5.4 Initialize all subsystems on startup

### 3.6 Utilities
- 3.6.1 JSON helpers: load, save, merge utilities
- 3.6.2 Time helpers: calculate sliding window, check reset times
- 3.6.3 Validation: ensure config files are valid YAML/JSON

---

## 4. File Structure

```
g4f-rate-limit-handler/
├── AGENTS.md                 # This file
├── QUESTIONS.md              # Questions for human clarification
├── config/
│   ├── config.yaml           # Main configuration
│   ├── providers.yaml       # Provider rate limits (initial)
│   └── model_rankings.yaml  # Initial model rankings
├── src/
│   ├── __init__.py
│   ├── error_logger.py      # Error logging subsystem
│   ├── rate_tracker.py     # Rate limit tracking subsystem
│   ├── model_ranker.py    # Dynamic ranking subsystem
│   ├── output_constraints.py # LLM output constraints
│   └── error_handler.py   # Main facade class
├── data/
│   ├── rate_limits.json   # Runtime rate limit data
│   ├── error_logs.json    # Error log storage
│   └── model_rankings.json # Runtime rankings
├── tests/
│   ├── __init__.py
│   ├── test_error_logger.py
│   ├── test_rate_tracker.py
│   ├── test_model_ranker.py
│   ├── test_output_constraints.py
│   └── test_integration.py
├── main.py                 # CLI entry point
└── requirements.txt       # Python dependencies
```

---

## 5. Testing Requirements

### 5.1 Unit Tests
- 5.1.1 Each module must have >80% test coverage
- 5.1.2 Test error classification accuracy with mock API responses
- 5.1.3 Test rate limit calculation (sliding window)
- 5.1.4 Test ranking algorithm with known historical data
- 5.1.5 Test output constraint enforcement

### 5.2 Integration Tests
- 5.2.1 Test full `ErrorHandler.execute_query()` flow
- 5.2.2 Test fallback chain when primary model unavailable
- 5.2.3 Test ranking update after simulated errors
- 5.2.4 Test config loading and validation

### 5.3 Test Fixtures
- 5.3.1 Use pytest fixtures for temp directories
- 5.3.2 Mock API responses for deterministic testing
- 5.3.3 Provide sample configs for testing

### 5.4 Test Execution
- 5.4.1 Run `pytest` from project root
- 5.4.2 Generate coverage report: `pytest --cov=src --cov-report=html`
- 5.4.3 All tests must pass before completion

---

## 6. Git Protocol

### 6.1 Branch Strategy
- 6.1.1 Work on feature branches: `feature