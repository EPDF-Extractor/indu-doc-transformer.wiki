# Quality Plan

This document defines the quality objectives and practices we follow to ensure the reliability, security, and maintainability of the project.

## Objectives

- Ensure critical functionality is reliable and well-tested.
- Maintain high code quality through automated checks and peer review.
- Catch regressions early with CI-driven testing and analysis.

## Test Strategy

### Testing types

- Unit tests for core logic and data processing.
- Integration tests to validate component interactions.

Each critical feature should be covered by the appropriate combination of tests above.

### Test coverage

- Target at least 80% code coverage for the codebase.
- Target at least 90% coverage for critical modules.
  - Target is not 100% because python \_\_main\_\_ functionality which is not used in the end product is not tested.
- Generate and review coverage reports on each pull request (CI/CD).
- Use coverage results to guide additional tests for untested critical paths.

## Peer Review and CI/CD

- All code changes must be peer-reviewed before merging.
- For larger changes, use Copilot-assisted review as an additional quality check.
- Continuous Integration runs automatically on every pull request:
  - Execute automated unit, integration, and end-to-end tests.
  - Fail the build if tests do not pass.
  - Publish test and coverage reports for reviewer inspection.
- Use CodeQL (or equivalent static analysis) in CI to identify potential vulnerabilities and code-quality issues.
- Builds and deployment pipelines are triggered on merges to the main branch to ensure stability.

## Goal alignment

- to ensure quality and alignment of the project with its goals, meetings with the customer are conducted on the weekly basis.
- every two weeks when iteration stops, results are syncronized, wrapped, and presented, feedback is received, next iteration goals are adjusted

## Defenition of Ready

- user story from the meeting is well-documented into issue(s)
- complexity has been estimated
- required data models and interfaces are available
- no blocking issues/dependencies are identified

## Defenition of Done

- Code is merged into master branch
- Tests are written up to required coverage and pass
- CodeQL checks pass
- No unresolved issues remain
- Documentation is up to date
- Features are reviewed by the customer at the meeting

## Change management handling

See [Contributing Guidelines](https://github.com/EPDF-Extractor/indu-doc-transformer/blob/master/CONTRIBUTING.md)

## Dependency management 

Selected libs must be available to use under MIT license. (Requirement UC3)
A verification is performed using custom github CI/CD hook.
