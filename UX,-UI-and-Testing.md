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

Tests covered normal cases, edge cases (empty lists, no matches) and input normalisation (case insensitivity, whitespace handling). All 17 tests passed successfully when run via ./gradlew test.

## Integration Testing

Integration tests were written using Ktor's built-in test engine (testApplication) in a separate file IntegrationTests.kt in the same directory as the unit tests. These tests verify the full HTTP layer (routing, JSON serialisation and business logic) working together end-to-end without starting a real server. The following endpoints were tested:

* /alerts — returns correct alert count
* /alerts/{siteId} — returns correct count for a specific site
* /site/{siteId} — returns correct reading count for a site
* /status/{status} — filters readings by status correctly

Security tests were also included, verifying that the API handles edge cases gracefully: unknown site IDs return a count of zero rather than an error, an empty dataset returns zero, unexpected status values return zero and a SQL injection-style input ('; DROP TABLE readings; --) is handled safely with no crash or unexpected behaviour.

## CI/CD

A GitHub Actions workflow ([.github/workflows/test.yml](https://github.com/Owais-Mahmood/COIL6/blob/claude/read-repo-lHwjt/.github/workflows/test.yml)) was configured to run the full test suite automatically on every push to any branch. This ensures that all 26 tests (unit and integration) are executed against the latest code whenever changes are pushed, providing continuous verification throughout the remainder of the project.

## Linter
We used linter to confirm the quality of our code. 
~~~
 ./gradlew ktlintCheck 
~~~
allowed us to spot any instances of our code which don't fit with the kotlin standard, and gradually edit them until the build was successful

# Frontend Manual Testing
As the system approached completion, manual testing was carried out across all pages to verify that the frontend behaved correctly under a range of conditions. Tests covered core user journeys, edge cases such as sites with no active alerts and visual consistency across both guest and government views. Any issues identified during testing were fed back to the relevant team member and resolved before the final submission.

### Login & Navigation
| Test | Expected Result | Result |
|---|---|---|
| Click "Continue as Guest" on login page | Redirects to guest dashboard | Pass |
| Click "Government Login" on login page | Redirects to government dashboard | Pass |
| Navigate between all pages using navbar | Correct page loads each time | Pass |
| Click browser back button after navigating | Previous page loads correctly | Pass |

### Guest Dashboard
| Test | Expected Result | Result |
|---|---|---|
| Dashboard loads with site selected | Readings display correctly | Pass |
| Change site using site selector | Data updates to reflect new site | Pass |
| Site with active alerts | Alert badges display with correct colour (amber/red) | Pass |
| Site with no active alerts | Clean "no alerts" message displayed | Pass |

### Government Dashboard
| Test | Expected Result | Result |
|---|---|---|
| Official Access badge visible | Badge renders correctly in header | Pass |
| Exports & Insights pill visible in navbar | Pill present and correctly styled | Pass |
| Logout button visible and correct colour | Button renders in blue not black | Pass |
| Current Exceedances panel loads | Alert rows display with correct badges | Pass |
| Most Recent Critical Alert panel | Shows most recent critical or clean message if none | Pass |
| SANS 241:2015 Thresholds card | All rows display with warning/critical pills | Pass |
| Response Protocol card visible | Regulatory text displays correctly | Pass |

### Alerts Pages
| Test | Expected Result | Result |
|---|---|---|
| Active alerts display for selected site | Alert rows render with correct metric and badge | Pass |
| No active alerts at site | Clean success message displayed | Pass |
| Warning badge styling | Amber badge renders correctly | Pass |
| Critical badge styling | Red badge renders correctly | Pass |

### Information Pages
| Test | Expected Result | Result |
|---|---|---|
| Guest information page loads | Page renders with correct nav links | Pass |
| Government information page loads | Page renders with government nav links | Pass |
| All nav links on government page point to government pages | No links redirect to guest pages | Pass |

### Responsiveness
| Test | Expected Result | Result |
|---|---|---|
| Dashboard viewed on mobile screen size | Layout adjusts, no overflow | Pass |
| Alerts page viewed on mobile | Content remains readable | Pass |
| Navbar on smaller screens | Navigation remains usable | Pass |