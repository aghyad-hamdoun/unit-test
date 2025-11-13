# Flutter Unit Testing Guide

## Overview
Unit tests validate the behavior of an individual class, function, or widget in isolation. In Flutter, they use the `test` package and run quickly, giving you confidence that business logic stays correct as your code evolves.

## Prerequisites
- Flutter SDK installed (`flutter --version` should work)
- An existing Flutter project initialized with `flutter create`
- Basic familiarity with Dart syntax

## Set Up the Test Environment
Flutter projects created with `flutter create` already include the `test` directory and add the `flutter_test` dependency. If you are adding tests to an older project, confirm the following in `pubspec.yaml`:

```
dev_dependencies:
  flutter_test:
    sdk: flutter
  test: ^1.24.0
```

Then fetch packages:

```
flutter pub get
```

## Add a Unit-Testable Class
Create or identify a class with logic you want to test. For example, in `lib/counter.dart`:

```
class Counter {
  int value = 0;

  void increment() => value++;
  void decrement() => value--;
}
```

This class contains no Flutter framework dependencies, making it ideal for a unit test.

## Write a Unit Test
Inside the `test` directory, create `counter_test.dart`:

```
import 'package:flutter_test/flutter_test.dart';
import 'package:unit_test/counter.dart';

void main() {
  group('Counter', () {
    late Counter counter;

    setUp(() {
      counter = Counter();
    });

    test('starts at 0', () {
      expect(counter.value, equals(0));
    });

    test('increments the value', () {
      counter.increment();
      expect(counter.value, equals(1));
    });

    test('decrements the value', () {
      counter.decrement();
      expect(counter.value, equals(-1));
    });
  });
}
```

Key points:
- Use `group` to organize related tests.
- Use `setUp` to reset shared state before each test.
- `expect(actual, matcher)` asserts behavior.

## Run Tests
Execute the entire suite from the project root:

```
flutter test
```

Or run a single file:

```
flutter test test/counter_test.dart
```

Use the `--coverage` flag to generate code coverage data:

```
flutter test --coverage
```

## Isolate Dependencies
For classes that depend on services or external APIs, mock those collaborators so the unit test stays deterministic. Popular patterns:
- Use Dart's `Fake` or `Mock` base classes from the `mocktail` package.
- Prefer constructor injection so dependencies can be replaced during tests.
- Avoid relying on `BuildContext`, `SharedPreferences`, or platform channels in unit tests; wrap them in abstractions instead.

Example using `mocktail`:

```
dev_dependencies:
  mocktail: ^1.0.0
```

```
class AnalyticsService {
  void track(String event) {}
}

class AnalyticsServiceMock extends Mock implements AnalyticsService {}

void main() {
  test('tracks an event', () {
    final analytics = AnalyticsServiceMock();
    final stats = Stats(analytics);

    stats.record();

    verify(() => analytics.track('record')).called(1);
  });
}
```

## Continuous Integration
- Add `flutter test` to your CI workflow (e.g., GitHub Actions, GitLab CI).
- Fail the pipeline on any test failure to block regressions.
- Optionally upload coverage reports to services like Codecov.

## Best Practices
- Keep tests small and focused on one behavior.
- Name files with the `_test.dart` suffix (e.g., `counter_test.dart`).
- Run tests locally before pushing changes.
- Document edge cases with dedicated tests.
- Treat tests as production code: refactor when duplication appears.

## Additional Resources
- Flutter Testing Docs: https://docs.flutter.dev/testing
- Dart `test` Package: https://pub.dev/packages/test
- Mocktail for Mocks: https://pub.dev/packages/mocktail