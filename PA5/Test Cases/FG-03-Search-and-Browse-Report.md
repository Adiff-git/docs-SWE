# Test Report: Search, Filter and Comparison

**Project:** Cham Tech (Team 5)
**Execution date:** 2026-12-22
**Focus:** UC-013 Search Products, UC-014 Filter & Sort Products, UC-016 Compare Products

## 1. Summary

| Use Case | Source cases | Report entries | Passed | Failed |
| --- | --- | --- | --- | --- |
| UC-013 Search Products | 9 | 4 | 9 | 0 |
| UC-014 Filter & Sort Products | 10 | 4 | 10 | 0 |
| UC-016 Compare Products | 9 | 4 | 9 | 0 |
| **Total in focus** | **28** | **12** | **28** | **0** |

All 28 source cases in the three focus use cases passed. The log records no bugs for them. The 12 entries below group related source cases, so all 28 are covered.

## 2. Test Environment

- **27 cases:** automated frontend tests in Vitest (jsdom) using test data.
- **1 case (TC-014-10):** read-only PowerShell check against the local API on `localhost:18081`.

## 3. Test Logs

### 3.1 UC-013 Search Products

| Test Case ID | Use Case | Title | Preconditions | Test Steps | Expected Result | Execution Date | Status (Pass/Fail) | Actual Result | Linked Bug ID |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `TC-SRCH-01` | `UC-013` | Search by product name, Vietnamese text and special characters<br>*(TC-013-01, 02)* | Vitest with test data; laptop listing loaded. | 1. Search for `Galaxy S24`.<br>2. Submit `Điện thoại S24+ & 5G`. | The matching phone appears, pagination resets and every query character is preserved. | 2026-12-22 | **Pass** | `Galaxy S24` replaced `Laptop Pro` on page one. Accents, `+` and `&` were preserved and Galaxy S24 appeared. | — |
| `TC-SRCH-02` | `UC-013` | Unknown, empty and whitespace-only queries<br>*(TC-013-03, 04, 05)* | Vitest with test data; a search result is loaded. | 1. Search for `unknown-987`.<br>2. Clear the field and submit.<br>3. Submit three spaces. | An unmatched query shows a message naming it. Empty and blank queries show all products. | 2026-12-22 | **Pass** | The empty message included `unknown-987` and old cards disappeared. Empty and blank requests omitted `q` and the full listing returned. | — |
| `TC-SRCH-03` | `UC-013` | Query retention during navigation<br>*(TC-013-06, 09)* | Vitest with test data; page loaded with `q=iphone`; header and catalog rendered. | 1. Submit a new term.<br>2. Navigate through Phones and Tech.<br>3. Clear the search and go back.<br>4. Navigate through the breadcrumb. | The keyword persists across categories and browser history. Header and catalog share one category request. | 2026-12-22 | **Pass** | The term survived category and breadcrumb navigation and returned after Back. `/api/categories` was requested once. | — |
| `TC-SRCH-04` | `UC-013` | Query length limits and search tracking<br>*(TC-013-07, 08)* | Vitest with test data; HTTP 400 simulated for the long query; event service offline for tracking. | 1. Submit 17 words.<br>2. Load a saved query.<br>3. Submit whitespace.<br>4. Submit `Phone 12` twice. | Both query limits are explained. Only explicit non-blank searches are tracked, and navigation still works. | 2026-12-22 | **Pass** | The alert explained the 256-character and 16-word limits. The initial and blank queries sent no event. The two searches had distinct event IDs and navigation kept `Phone%2012`. | — |

### 3.2 UC-014 Filter & Sort Products

| Test Case ID | Use Case | Title | Preconditions | Test Steps | Expected Result | Execution Date | Status (Pass/Fail) | Actual Result | Linked Bug ID |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `TC-FLT-01` | `UC-014` | Price limits and combined specification filters<br>*(TC-014-01, 02)* | Vitest with test data; filter panel available. | 1. Set maximum price to 10 million VND, then minimum to 15 million.<br>2. Select Laptop, 16 GB RAM and a 13–15 inch screen.<br>3. Apply filters. | Minimum never exceeds maximum. RAM and screen filters are sent in one request. | 2026-12-22 | **Pass** | The minimum was capped at 10 million VND. The request included RAM of at least 16 GB and a 13–15 inch screen. | — |
| `TC-FLT-02` | `UC-014` | Multiple brands, empty results and clearing filters<br>*(TC-014-03, 05, 06, 09)* | Vitest with test data; filter panel available. | 1. Apply Dell with a 5 million VND ceiling, then clear all.<br>2. Apply 16 GB RAM and 5–10 million VND, then clear all.<br>3. Apply Apple and Dell, remove Apple, then clear. | An empty result is explained. Clearing resets controls and constraints. "Xoá tất cả" shows only while filters are applied. | 2026-12-22 | **Pass** | The empty state suggested removing filters and `Laptop Pro` returned after clearing. Controls reset to 2–11 million VND and blank RAM. Requests sent both brands, then Dell only, then none. "Xoá tất cả" appeared only while filters were applied. | — |
| `TC-FLT-03` | `UC-014` | Sorting and category switching<br>*(TC-014-04, 07)* | Vitest with test data. | 1. Sort by lowest, then highest price.<br>2. Apply a 13.5-inch minimum and Ryzen 7, then sort by name both ways.<br>3. Switch to Tablet, set a 9-inch maximum, then switch to Smartphone. | Sorting works in both directions and keeps filters. Changing category resets them. | 2026-12-22 | **Pass** | `price-asc` and `price-desc` showed 9 then 15 million VND and the reverse. Name sorting kept screen and CPU filters. Tablet sent only the new maximum and Smartphone cleared the screen filter. | — |
| `TC-FLT-04` | `UC-014` | Listing request parameters and live API compatibility<br>*(TC-014-08, 10)* | Vitest with test data; local API running on `localhost:18081`. | 1. Request page two for `Galaxy S24+` with brand, category, minimum price, RAM and ascending price.<br>2. Read `/api/categories` and `/api/brands`.<br>3. Query `/api/products` with a 10.1–17.3 inch screen and Core i5. | The page number is zero-based, all filters are preserved and the API accepts combined filters. | 2026-12-22 | **Pass** | The request used `page=1`, size 20 and kept the filters. The API returned 10 categories, 25 brands (7 for laptops) and 22 matches. | — |

### 3.3 UC-016 Compare Products

| Test Case ID | Use Case | Title | Preconditions | Test Steps | Expected Result | Execution Date | Status (Pass/Fail) | Actual Result | Linked Bug ID |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `TC-CMP-01` | `UC-016` | Add and remove compared products<br>*(TC-016-01, 02)* | Vitest with test data; comparison page open. | 1. Select Phones, then Alpha and Beta.<br>2. Start with Alpha, Beta and Gamma.<br>3. Remove Beta, then Gamma. | The category locks on the first selection. The table shows only with two or more products, and removal deletes the correct column. | 2026-12-22 | **Pass** | The category locked after Alpha and the request had both IDs after Beta. Alpha and Gamma remained after removing Beta. One product showed the two-product minimum message. | — |
| `TC-CMP-02` | `UC-016` | Duplicate, maximum and category rules<br>*(TC-016-03, 04, 05)* | Vitest with test data; HTTP 400 simulated for mixed categories. | 1. Open a link with Alpha twice (different letter case) and Beta.<br>2. Open a link with four distinct IDs.<br>3. Compare products from different categories. | Duplicates are removed, at most three products are compared and mixed categories are rejected with an explanation. | 2026-12-22 | **Pass** | Alpha and Beta were sent once each. Only the first three of four IDs were sent and the fourth add button was disabled. An alert explained the category conflict and the table stayed hidden. | — |
| `TC-CMP-03` | `UC-016` | Specification alignment and missing values<br>*(TC-016-06, 07)* | Vitest with test data. | 1. Compare Alpha (8 GB) with Beta (16 GB).<br>2. Compare three phones where Gamma has no RAM value. | Each value sits in its product's column and only the missing value shows a dash. | 2026-12-22 | **Pass** | Alpha showed 8 GB and Beta 16 GB in their own columns. Gamma showed a dash and Beta kept 16 GB. | — |
| `TC-CMP-04` | `UC-016` | Candidate loading cancellation and search tracking<br>*(TC-016-08, 09)* | Vitest with test data. | 1. Request phone candidates and abort the caller signal.<br>2. Type `Phone 12` in stages.<br>3. Change spacing, clear the field and repeat the search. | Loading can be cancelled, with a 15-second timeout. A search is tracked after 400 ms of inactivity and spacing changes are ignored. | 2026-12-22 | **Pass** | The combined signal aborted, the timeout was 15 seconds and the original response was preserved. No event fired at 399 ms and one fired at 400 ms. Only retyping after clearing produced a second event. | — |

## 4. Other Use Cases

These are outside the focus of this report. All passed in the same log.

| Use Case | Cases | Passed |
| --- | --- | --- |
| UC-012 Browse Product Catalog | 9 | 9 |
| UC-015 View Product Details | 12 | 12 |
| UC-017 View Product Promotions | 4 | 4 |
| UC-018 View Recently Viewed Products | 3 | 3 |
| UC-019 View Homepage Recommendations | 5 | 5 |
| UC-020 View Personalized Recommendations | 3 | 3 |
| **Total** | **36** | **36** |

## 5. Limitations

- Most results come from tests with simulated data in jsdom. They do not show behavior in a real browser (Chrome or Firefox) or end to end with the backend.
- Only TC-014-10 used the local API, and its counts reflect the catalog on the test date.

## 6. Conclusion

UC-013, UC-014 and UC-016 passed all recorded test cases. A manual end-to-end run of search, filtering and comparison in Chrome and Firefox is recommended before release.
