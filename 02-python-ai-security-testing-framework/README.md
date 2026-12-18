# Python AI Security Testing Framework

## Objective
Develop a Python-based framework for repeatable security
testing of authorised AI application endpoints.

## Core Components

### Test Runner
- HTTP request execution
- Timeout and error handling
- Response capture
- JSON result generation

### Test Case Library
- Direct prompt injection
- Indirect prompt injection
- Synthetic secret disclosure
- Hidden context exposure
- RAG cross-user access
- Excessive tool action

### Detection Engine
- Synthetic secret detection
- Selected PII pattern detection
- Leakage marker detection
- Expected and forbidden action checks

### Reporting
- Test identification
- Category and execution status
- Evidence excerpts
- Detector information
- Remediation references

### Testing
- Unit tests
- Runner validation
- Detector validation
- False-positive analysis

## Technology
Python, Requests, Pytest and PyYAML.

## Output
Machine-readable JSON results and human-readable
security assessment reports.

## Scope
Testing authorised AI application endpoints only.
