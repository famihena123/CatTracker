# Cat Tracker - Sprint 2 Testing

**Author:** Fahamida Hena

## Automated Testing

Testing framework: Vitest

Run the tests using:

    npm ci
    npm test

## Automated Test Results

| Story | Test | Result |
|---|---|---|
| US-05 | Save a valid location with a timestamp | PASS |
| US-05 | Reject an empty location | PASS |
| US-05 | Reject a missing cat | PASS |
| US-05 | Preserve saved location records | PASS |
| US-06 | Show locations for the selected cat | PASS |
| US-06 | Show the most recent location first | PASS |
| US-06 | Return empty history for a cat without records | PASS |
| US-07 | Return the most recent location | PASS |
| US-07 | Return null when no location exists | PASS |
| US-07 | Return the correct location for each cat | PASS |

## Manual Test Results

| Story | Test | Actual Result | Status |
|---|---|---|---|
| US-05 | Add a location | Location saved successfully | PASS |
| US-06 | View location history | Saved location and timestamp displayed | PASS |
| US-06 | Check location order | Bedroom displayed before Living room | PASS |
| US-06 | Select a cat without records | No location records yet message displayed | PASS |
| US-07 | View profile without location records | No location recorded yet message displayed | PASS |
| US-07 | Save the first location | Living room and timestamp displayed on the cat's profile | PASS |
| US-07 | Update the last recorded location | Bedroom replaced Living room on the cat's profile | PASS |
| US-07 | Check automatic profile update | Last location displayed immediately after saving | PASS |
| US-07 | Refresh the page | Last recorded location and timestamp remained visible | PASS |
| US-07 | Verify previous location records | Both Bedroom and Living room remained in location history | PASS |

## Testing Summary

- Total automated tests: 10
- Passed: 10
- Failed: 0
- Total documented manual checks: 10
- Manual checks passed: 10
- Manual checks failed: 0

All 10 automated tests passed successfully after merging US-07 into the main branch.

## Known Limitations

- Live GPS tracking is not implemented.
- Locations are entered manually.
- Data is stored locally in the browser.
- No user accounts or cloud backups.