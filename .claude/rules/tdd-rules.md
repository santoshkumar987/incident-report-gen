# TDD Rules

## Use the London School of Thought TDD:
1. Start at the outer, feature layer
2. Implement the underlying functionality later
3. Focus on testing the functionality exposed to the outer world

## Follow the Red-Green-Refactor cycle at the feature level:
1. Red: Write a failing test that describes a specific business use case or feature behavior at the boundary of your module/application.
2. Green: Write the minimum production code to make the feature behave correctly.
3. Refactor: Clean up the internals. Extract classes and methods aggressively without fear, knowing your feature boundary tests will keep you safe.

## Writing Tests
1. Target the Public API / Outer Boundary: The Act (When) step should preferrably invoke the interfaces or endpoints exposed to the consumer. Treat everything else as a private implementation detail, even if the methods are technically public within your module.
2. Name tests after business behavior, not implementation details: e.g., should_rejectOrder_when_inventoryIsDepleted (instead of should_returnEmpty_when_inputIsNull).
3. Structure each test with Arrange (Given) / Act (When) / Assert (Then) sections (use a blank line between each to clearly separate state setup, trigger, and validation).

## Test Doubles (State over Interaction)
1. Prefer fakes, in-memory repositories, and stubs over mocks.
2. Verify the final state or output of the system rather than how the system achieved it.
3. Minimize mocking: Only mock when verifying an interaction with an external system (e.g., sending an email, calling a third-party payment gateway) is the core point of the test.

## Coverage & Focus
1. Do not write unit tests for every public method or internal class. Internal logic should be tested implicitly by exercising the feature's entry point.
2. Drive coverage via use cases: Every feature or exposed endpoint requires tests for its primary business flows (happy paths) and domain-specific error paths.
3. Define boundaries clearly: If a chunk of logic becomes complex enough to warrant its own isolated tests, extract it into a dedicated, cohesive service with its own clear, tested boundary.

## Fixing Bugs
1. Before changing any code, write a failing test at the feature boundary that reproduces the bug exactly as the user/system experienced it.
2. Never modify an existing test just to make it pass — fix the implementation instead.
