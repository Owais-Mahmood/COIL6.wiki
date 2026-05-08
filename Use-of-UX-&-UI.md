# Backend Testing

Backend unit testing was implemented using Kotlin's built-in kotlin.test library. A test file (UnitTests.kt) was created in app/src/test/kotlin/backend/ covering the core data processing functions in DataCollection.kt. A shared makeReading() helper function was used to construct test data cleanly without repeating all fields for every test case.

The following functions were tested:
* safeDouble
* safeInt
* getReadingsForSite
* getAlertReadings
* getReadingsByStatus
* getAlertReadingsForSite
* getAlertTypeBreakdownForSite
* getLatestReadingForSite

Tests covered normal cases, edge cases (empty lists, no matches), and input normalisation (case insensitivity, whitespace handling). All 17 tests passed successfully when run via ./gradlew test.

## Integration Testing

Integration tests were written using Ktor's built-in test engine (testApplication) in a separate file IntegrationTests.kt in the same directory as the unit tests. These tests verify the full HTTP layer — routing, JSON serialisation, and business logic — working together end-to-end without starting a real server. The following endpoints were tested:

* /alerts — returns correct alert count
* /alerts/{siteId} — returns correct count for a specific site
* /site/{siteId} — returns correct reading count for a site
* /status/{status} — filters readings by status correctly

Security tests were also included, verifying that the API handles edge cases gracefully: unknown site IDs return a count of zero rather than an error, an empty dataset returns zero, unexpected status values return zero, and a SQL injection-style input ('; DROP TABLE readings; --) is handled safely with no crash or unexpected behaviour.

## CI/CD

A GitHub Actions workflow ([.github/workflows/test.yml](https://github.com/Owais-Mahmood/COIL6/blob/claude/read-repo-lHwjt/.github/workflows/test.yml)) was configured to run the full test suite automatically on every push to any branch. This ensures that all 26 tests — unit and integration — are executed against the latest code whenever changes are pushed, providing continuous verification throughout the remainder of the project.CI/CD