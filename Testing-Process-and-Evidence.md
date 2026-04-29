## Testing Approach

The project uses automated backend testing with Python `unittest`.

The main goals of testing are:

- confirm core customer flows still work
- protect manager-only actions
- verify database-backed booking behaviour
- check regression risk after sprint changes
- confirm reporting, security, and route features remain stable

The tests are stored in:

- `tests/test_server.py`

## Test Environment

The tests run against:

- a temporary SQLite database
- a temporary local HTTP server instance
- the real backend request handlers

This means the tests check realistic API behaviour rather than only isolated utility functions.

## What Is Covered

The automated suite currently covers:

- customer registration
- manager registration restriction
- login validation
- session restore and logout
- booking creation
- booking ending
- booking extension
- manager booking cancellation
- walk-in booking support
- saved-card reuse
- price update permissions
- issue reporting
- issue escalation
- issue resolution
- nearby store generation
- manager store creation, editing, and deletion
- manager scooter creation, price update, and deletion
- generated booking route data
- statistics output
- static frontend delivery

## Test Process During Development

The team followed this testing process:

1. implement a backend feature
2. run the existing test suite
3. fix regressions if any test fails
4. add new tests for important Sprint 3 or Sprint 4 behaviour
5. rerun the full suite
6. use the latest passing result as evidence for wiki and demonstration

This helped reduce the risk that new manager or security features would break earlier booking functionality.

## Latest Test Command

Run the full suite with:

```powershell
python -m unittest discover -s tests -v
```

## Latest Test Result

Latest recorded result:

```text
Ran 29 tests
OK
```

## Strengths of the Current Testing Process

- tests are easy to run locally
- no third-party framework is required
- temporary databases keep the tests isolated
- booking, issue, and manager APIs are tested through realistic HTTP requests
- regression coverage improved across the sprints

## Remaining Limitations

- the tests focus mainly on backend behaviour rather than frontend interaction
- concurrent multi-client usage is not stress-tested in depth
- accessibility and responsive behaviour are checked mainly through manual review rather than automation

## Manual Testing Areas

In addition to automated tests, the team also used manual checking for:

- map display
- booking page interaction
- booking route expansion
- manager portal navigation
- statistics page layout
- form usability and visual clarity

## Evidence for Submission

Useful evidence for report or demo:

- screenshot of the terminal test result
- reference to `tests/test_server.py`
- summary of covered features
- explanation that the suite was extended during Sprint 3 and Sprint 4
