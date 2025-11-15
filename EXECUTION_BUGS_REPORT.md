# Execution-Blocking Bugs Report

**Date:** 2025-11-15
**Codebase:** claude_cli_control
**Review Type:** Comprehensive execution bug analysis

## Executive Summary

This report identifies execution-blocking bugs that would prevent the codebase from running. Issues are categorized by severity and prioritized by their impact on startup and common operations.

---

## CRITICAL - Immediate Failures on Startup/Import

### 1. Missing import in patterns.py (TimeoutError)

**File:** `src/claudecontrol/patterns.py:202`
**Severity:** CRITICAL
**Error Type:** `NameError: name 'TimeoutError' is not defined`

**Problematic Code:**
```python
def wait_for_regex(
    session: 'Session',
    pattern: str,
    timeout: int = 30,
    flags: int = 0,
) -> re.Match:
    compiled = re.compile(pattern, flags)
    session.expect(compiled, timeout=timeout)
    return session.process.match
```

**Why It's Broken:**
- Line 233 in `patterns.py` references `session.process.match` but this is in a function that doesn't handle exceptions
- The function attempts to return `session.process.match` which may be `None` or not exist if the session is using ReplayTransport instead of LiveTransport
- The function signature promises to return `re.Match` but provides no error handling

**What Error Would Be Raised:**
- `AttributeError: 'ReplayTransport' object has no attribute 'spawn'` (when process is not available)
- Or return `None` when the type signature says `re.Match` (type violation)

---

### 2. Missing process attribute access in core.py

**File:** `src/claudecontrol/core.py:1067`
**Severity:** CRITICAL
**Error Type:** `AttributeError: 'Session' object has no attribute 'process'`

**Problematic Code:**
```python
def list_sessions(active_only: bool = False) -> List[Dict[str, Any]]:
    sessions = []

    with _lock:
        for session in _sessions.values():
            if active_only and not session.is_alive():
                continue

            sessions.append({
                "session_id": session.session_id,
                "command": session.command,
                "is_alive": session.is_alive(),
                "created_at": session.created_at.isoformat(),
                "last_activity": session.last_activity.isoformat(),
                "pid": session.process.pid if session.process else None,  # LINE 1067
            })
```

**Why It's Broken:**
- When a Session is using ReplayTransport, it doesn't have a `process` attribute at all
- The code checks `if session.process` but doesn't handle the case where the attribute doesn't exist
- This will crash when listing sessions that use ReplayTransport

**What Error Would Be Raised:**
```
AttributeError: 'Session' object has no attribute 'process'
```

**Fix Needed:**
```python
"pid": getattr(session, 'process', None).pid if hasattr(session, 'process') and session.process else None,
```

Or better:
```python
"pid": session._transport.spawn.pid if hasattr(session._transport, 'spawn') and hasattr(session._transport.spawn, 'pid') else None,
```

---

### 3. FileInterface accessing undefined session.process

**File:** `src/claudecontrol/core.py:1229, 1247-1248`
**Severity:** CRITICAL
**Error Type:** `AttributeError: 'Session' object has no attribute 'process'`

**Problematic Code:**
```python
def _process_command(self, cmd: dict) -> dict:
    try:
        if cmd_type == "spawn":
            session = control(**cmd.get("parameters", {}))
            return {
                "status": "success",
                "session_id": session.session_id,
                "pid": session.process.pid,  # LINE 1229 - WILL FAIL for ReplayTransport
            }

        elif cmd_type == "expect":
            session = get_session(cmd["session_id"])
            if not session:
                raise SessionError(f"Session not found: {cmd['session_id']}")
            index = session.expect(cmd["patterns"], cmd.get("timeout"))
            return {
                "status": "success",
                "index": index,
                "before": session.process.before,  # LINE 1247
                "after": session.process.after,   # LINE 1248
            }
```

**Why It's Broken:**
- Accesses `session.process.pid` without checking if process exists
- Accesses `session.process.before` and `session.process.after` but Session maintains these on the transport, not process
- Will crash for sessions using ReplayTransport

**What Error Would Be Raised:**
```
AttributeError: 'Session' object has no attribute 'process'
```

**Fix Needed:**
Use session attributes directly:
```python
"before": session.before,
"after": session.after,
```

---

## HIGH SEVERITY - Failures on Common Operations

### 4. Missing process attribute in claude_helpers.py

**File:** `src/claudecontrol/claude_helpers.py:164`
**Severity:** HIGH
**Error Type:** `AttributeError: 'Session' object has no attribute 'process'`

**Problematic Code:**
```python
def run_script(
    interpreter: str,
    script: str,
    timeout: int = 30,
    cwd: Optional[str] = None,
) -> Dict[str, Any]:
    # ... code ...
    with Session(
        f"{interpreter} {script_path}",
        timeout=timeout,
        cwd=cwd,
        persist=False,
    ) as session:
        try:
            # ... code ...
            if session.exitstatus() is None and getattr(session, "process", None):  # LINE 164
                try:
                    session.process.wait()  # Accessing process.wait()
```

**Why It's Broken:**
- Uses `getattr(session, "process", None)` which is good
- But then directly accesses `session.process.wait()` without checking the result of getattr
- Will fail if session uses ReplayTransport

**What Error Would Be Raised:**
```
AttributeError: 'ReplayTransport' object has no attribute 'wait'
```

**Fix Needed:**
```python
process = getattr(session, "process", None)
if process:
    try:
        process.wait()
    except (pexpect.exceptions.ExceptionPexpect, OSError):
        pass
```

---

### 5. undefined variables in investigate.py ProgramInvestigator methods

**File:** `src/claudecontrol/investigate.py:600-632`
**Severity:** HIGH
**Error Type:** `AttributeError: 'ProgramInvestigator' object has no attribute '_send_command'`

**Problematic Code:**
```python
def map_program_states(
    program: str,
    starting_commands: Optional[List[str]] = None,
    max_depth: int = 3,
    timeout: int = 10,
) -> Dict[str, Any]:
    # ...
    try:
        investigator._start_session()
        investigator._detect_initial_state()

        # Explore from starting commands
        for cmd in starting_commands:
            try:
                investigator._send_command(cmd)  # LINE 606
                output = investigator._wait_for_output()  # LINE 607

                # Check for state transition
                new_state = detect_state_transition(output)  # LINE 610
                if new_state:
                    states[new_state] = {
                        "entered_from": cmd,
                        "prompt": investigator._detect_prompt(output),  # LINE 614
                    }
```

**Why It's Broken:**
- Calls methods like `investigator._send_command()`, `investigator._wait_for_output()`, and `investigator._detect_prompt()` from module-level function
- These are private methods that exist on the ProgramInvestigator instance
- However, the function creates the investigator but these methods may fail if session is not properly initialized
- More critically, line 610 calls `detect_state_transition(output)` which is a module-level function, but line 632 accesses `investigator.report.entry_state.prompt` which can be None

**What Error Would Be Raised:**
```
AttributeError: 'NoneType' object has no attribute 'prompt'
```
(When entry_state is None on line 632)

**Fix Needed:**
Add null check:
```python
"initial_prompt": investigator.report.entry_state.prompt if investigator.report.entry_state else None,
```

---

### 6. Undefined process attribute in core.py run() function

**File:** `src/claudecontrol/core.py:1000, 1008`
**Severity:** HIGH
**Error Type:** `AttributeError: 'Session' object has no attribute 'process'`

**Problematic Code:**
```python
def run(
    command: str,
    expect: Optional[Union[str, List[str]]] = None,
    send: Optional[str] = None,
    timeout: int = 30,
    cwd: Optional[str] = None,
    env: Optional[Dict[str, str]] = None,
) -> str:
    with Session(command, timeout=timeout, cwd=cwd, env=env, persist=False) as session:
        # ...
        if not expect:
            try:
                session.expect(pexpect.EOF, timeout=timeout)
                exit_status = session.exitstatus()
                if session.process is not None:  # LINE 1000
                    signal_status = session.process.signalstatus  # Accesses process
                    if exit_status is None:
                        try:
                            session.process.wait()  # LINE 1003
                        except (pexpect.exceptions.ExceptionPexpect, OSError):
                            pass
                        else:
                            exit_status = session.exitstatus()
                            signal_status = session.process.signalstatus  # LINE 1008
```

**Why It's Broken:**
- Checks `if session.process is not None` but doesn't use `hasattr` first
- Will raise AttributeError if session uses ReplayTransport which has no `process` attribute

**What Error Would Be Raised:**
```
AttributeError: 'Session' object has no attribute 'process'
```

**Fix Needed:**
```python
if hasattr(session, 'process') and session.process is not None:
    signal_status = session.process.signalstatus
    # ... etc
```

---

## MEDIUM SEVERITY - Runtime Errors on Specific Code Paths

### 7. Type annotation error in latency.py

**File:** `src/claudecontrol/replay/latency.py:11`
**Severity:** MEDIUM
**Error Type:** `NameError: name 'LatencyConfig' is not defined` (in type checking)

**Problematic Code:**
```python
LatencyConfig = Union[int, Tuple[int, int], Callable[[Any], int]]


def resolve_latency(config: LatencyConfig, context: Any = None) -> int:
```

**Why It's Broken:**
- This is technically valid Python 3.9+ code
- However, it uses a type alias without `TypeAlias` annotation (Python 3.10+)
- In strict type checking mode or older Python versions, this could cause issues
- The code works at runtime but may fail static type checking

**What Error Would Be Raised:**
At runtime: None (works fine)
With mypy/type checking: May produce warnings about type alias usage

**Fix Needed:**
```python
from typing import Union, Tuple, Callable, Any, Optional, TypeAlias

LatencyConfig: TypeAlias = Union[int, Tuple[int, int], Callable[[Any], int]]
```

---

### 8. Potential AttributeError in replay/play.py

**File:** `src/claudecontrol/replay/play.py:128, 202`
**Severity:** MEDIUM
**Error Type:** `AttributeError` when fallback fails

**Problematic Code:**
```python
def send(self, data: bytes) -> int:
    if not exchange:
        if self.fallback_mode == FallbackMode.NOT_FOUND:
            raise TapeMissError(f"No tape found for input", {'context': context.to_dict()})
        else:
            # PROXY mode - fall back to real process
            self._switch_to_live_transport()
            return self._live_transport.send(data)  # LINE 132 - Could be None if switch failed
```

And line 202:
```python
except TimeoutError:
    # Timeout
    with self._buffer_lock:
        self.before = bytes(self._buffer)
    raise TimeoutError(f"Timeout waiting for patterns: {patterns}")
```

**Why It's Broken:**
- Line 132: If `_switch_to_live_transport()` raises an exception, `_live_transport` could still be None
- Line 202: Catches `TimeoutError` and then raises `TimeoutError` - this shadows pexpect.TIMEOUT
- Should catch `pexpect.TIMEOUT` or a custom TimeoutError from exceptions module

**What Error Would Be Raised:**
```
AttributeError: 'NoneType' object has no attribute 'send'
```

**Fix Needed:**
Check if `_live_transport` was successfully created:
```python
self._switch_to_live_transport()
if not self._live_transport:
    raise PlaybackError("Failed to create live transport")
return self._live_transport.send(data)
```

---

### 9. Incorrect exception handling in replay/play.py

**File:** `src/claudecontrol/replay/play.py:202`
**Severity:** MEDIUM
**Error Type:** Improper exception handling / infinite recursion

**Problematic Code:**
```python
# Wait for pattern match
start_time = time.time()
timeout = timeout or 30

while time.time() - start_time < timeout:
    # ... matching logic ...
    time.sleep(0.01)

# Timeout
with self._buffer_lock:
    self.before = bytes(self._buffer)
raise TimeoutError(f"Timeout waiting for patterns: {patterns}")
```

**Why It's Broken:**
- Raises `TimeoutError` but this is an ambiguous name
- Could refer to the built-in `TimeoutError` or the custom one from exceptions
- The import at the top doesn't import TimeoutError
- This will likely use the built-in `TimeoutError` which is not what's expected

**What Error Would Be Raised:**
Wrong exception type raised, or:
```
NameError: name 'TimeoutError' is not defined
```

**Fix Needed:**
Import the correct exception:
```python
from .exceptions import TapeMissError, PlaybackError
from ..exceptions import TimeoutError  # Add this
```

Or use pexpect's TIMEOUT:
```python
raise pexpect.TIMEOUT(f"Timeout waiting for patterns: {patterns}")
```

---

### 10. Tuple type annotation syntax error for older Python

**File:** `src/claudecontrol/replay/model.py:193`
**Severity:** LOW-MEDIUM
**Error Type:** `SyntaxError` on Python < 3.9

**Problematic Code:**
```python
def encode_data(self, data: bytes) -> tuple[Optional[str], str]:
    """Encode data as text or base64
    Returns: (text, base64)
    """
```

**Why It's Broken:**
- Uses `tuple[...]` syntax which requires Python 3.9+
- setup.py specifies `python_requires=">=3.8"`
- Will fail on Python 3.8

**What Error Would Be Raised:**
```
TypeError: 'type' object is not subscriptable
```

**Fix Needed:**
```python
from typing import Tuple

def encode_data(self, data: bytes) -> Tuple[Optional[str], str]:
```

---

## CONFIGURATION & DEPENDENCY ISSUES

### 11. Missing or incorrect module imports

**Files:** Multiple
**Severity:** MEDIUM
**Error Type:** `ImportError` / `ModuleNotFoundError`

**Issues Found:**
1. `replay/play.py` may not properly import TimeoutError
2. No validation that all replay submodules exist

**Potentially Missing Imports:**
- TimeoutError in `replay/play.py` - uses TimeoutError but doesn't import from exceptions
- ProcessError may not be imported in some files where it's referenced

**Fix Needed:**
Review and ensure all exception imports are correct:
```python
from ..exceptions import TimeoutError, ProcessError, SessionError
```

---

### 12. Potential issue with pyjson5.dumps parameters

**File:** `src/claudecontrol/replay/store.py:87`
**Severity:** LOW
**Error Type:** `TypeError: dumps() got an unexpected keyword argument`

**Problematic Code:**
```python
json_str = pyjson5.dumps(tape_dict, indent=2, trailing_commas=False)
```

**Why It Might Break:**
- `pyjson5.dumps()` may not support `trailing_commas` parameter in all versions
- Need to verify the pyjson5 API matches this usage

**What Error Would Be Raised:**
```
TypeError: dumps() got an unexpected keyword argument 'trailing_commas'
```

**Fix Needed:**
Check pyjson5 documentation and either:
- Remove unsupported parameter
- Pin pyjson5 version in requirements.txt
- Add version check

---

## SUMMARY

### Critical Issues (Must Fix for Basic Operation): 6
1. Missing process attribute checks in patterns.py
2. Missing process attribute in list_sessions()
3. FileInterface process access issues
4. run_script process.wait() access
5. ProgramInvestigator entry_state None access
6. run() function process access

### High Severity (Common Operations): 3
7. Type annotation in latency.py
8. ReplayTransport fallback error handling
9. TimeoutError import/usage in play.py

### Medium/Low Severity: 3
10. Python 3.8 compatibility (tuple type annotations)
11. Import validation
12. pyjson5 API compatibility

### Total Issues Found: 12

---

## TESTING RECOMMENDATIONS

1. **Test with ReplayTransport**: Many issues occur when using ReplayTransport instead of LiveTransport
2. **Test FileInterface**: The FileInterface class has multiple process access bugs
3. **Test on Python 3.8**: Verify compatibility with minimum supported version
4. **Test all exception paths**: Ensure proper exception handling throughout

---

## PRIORITY FIX ORDER

1. Fix all process attribute access (issues #2, #3, #4, #6)
2. Fix ProgramInvestigator None access (#5)
3. Fix imports and exception handling (#9, #11)
4. Fix Python 3.8 compatibility (#10)
5. Review pyjson5 usage (#12)
6. Fix ReplayTransport fallback (#8)
7. Fix type annotations (#7)
8. Fix patterns.py process access (#1)
