# Workflow Evaluation Case Study

This document compares two AI-assisted development rounds for the same feature—a User Profile Settings validation module—using different prompt specificity. Round One used a vague, open-ended request; Round Two used explicit constraints, output contracts, and a verification step.

**Branches referenced:**

- Round One (Vague): `composer/class` / `feature/vague-validation`
- Round Two (Precise): `feature/precise-validation`

---

### 1. Concrete Code Differences

- **Round One (Vague):** Generated a single 300+ line monolithic file (`profileSettingsValidator.js`) that validated a generic "profile form" rather than the required settings contract. It invented unrequested fields—`fullName`, `bio`, `phone`, `website`, `dateOfBirth`, and a three-field password-change flow—while completely omitting `notificationPreferences`. Usernames allowed underscores and ran 3–30 characters instead of the required 3–15 alphanumeric-only rule. Email validation used a basic regex with no domain-structure checks and no lowercasing. The return shape was `{ isValid: boolean, errors: Record<string, string> }` instead of the required `{ success: boolean, data?: object, errors?: string[] }`. Sanitization was limited to trimming strings; there was no dedicated sanitizer or manager layer. The AI also added a spurious `node.js` npm dependency and used CommonJS exports.
- **Round Two (Precise):** Created a modular four-file layout—`profileSettingsSanitizer.js`, `profileSettingsValidator.js`, `profileSettingsManager.js`, and `index.js`—with a clear sanitize → validate → respond pipeline. Each field validator (`validateUsername`, `validateEmail`, `validatePassword`, `validateNotificationPreferences`) was isolated with explicit `typeof` guards before pattern checks. Email validation included both format and domain-structure regexes. Input was sanitized (trim + lowercase email) before validation. The manager returned the exact contract: `{ success, data?, errors? }`, with validated `data` excluding the raw password. The module used native ESM, zero external libraries, and a `node:test` runner wired through `npm test`.

---



### 2. Time & Effort Metrics

- **Round One:** Took ~2 minutes to generate and produced 5 passing tests, giving a false sense of completeness. However, the output did not match the required API or field set. Bringing it to production-ready would require an estimated **45 minutes** of manual work: stripping invented fields, adding `notificationPreferences` validation, implementing email lowercasing, refactoring to the `{ success, data, errors }` contract, splitting the monolith into sanitizer/validator/manager modules, removing the bogus `node.js` dependency, and writing ~18 additional edge-case tests (SQL injection, empty objects, boundary values). The AI also burned time fixing its own broken test assertion mid-generation (`"short"` failed the length check before the complexity check).
- **Round Two:** Took ~8 minutes to plan, generate, and run automated tests end-to-end. All **23 tests passed on the first full run** with zero post-generation fixing. Total delivery—from prompt to verified, merge-ready code—was significantly faster because the precise constraints eliminated scope ambiguity upfront and the verification step caught regressions immediately.

---



### 3. AI Errors Caught

- **Round One — scope creep:** The AI assumed a full social-profile form and built validators for bio, phone, website, and date-of-birth that were never requested. I caught this by comparing the output against the intended settings contract and noting the missing `notificationPreferences` object entirely.
- **Round One — bogus dependency:** The AI added `"node.js": "^0.0.1-security"` to `package.json`—a known npm placeholder package, not the Node.js runtime. This would have shipped a useless dependency had it not been flagged during review.
- **Round One — self-contradicting test:** During generation, one test failed because the AI used `"short"` as a new password expecting a complexity error, but the length validator fired first with a different message. The AI patched the test data rather than questioning whether the validation order matched the spec.
- **Round Two — shell environment friction:** The test runner returned no output in the sandboxed shell on the first attempt. I retried with full permissions and confirmed all 23 tests passed. This was an environment issue, not a logic bug, but it reinforced why the prompt's explicit "run the tests" step matters—it forces verification rather than assuming correctness.

---



### 4. Edge Cases & Reliability


| Edge Case                      | Round One (Vague)                                                                                                                                                               | Round Two (Precise)                                                                                                                                                |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **SQL injection in username**  | Not tested. Usernames allow `_`, so payloads like `admin'; DROP TABLE--` are rejected only incidentally by the regex—not by explicit security-minded design or dedicated tests. | Explicitly tested with 5 malicious payloads (`admin'; DROP TABLE--`, `' UNION SELECT...`, etc.). Alphanumeric-only regex rejects all injection attempts by design. |
| **Invalid email domains**      | Basic format regex only (`user@domain` passes format check in some cases). No domain-structure validation. No lowercasing—`User@Example.COM` stored as-is.                      | Separate format and domain regexes reject `user@nodomain`, `user@.com`, `user@domain..com`, etc. Emails sanitized to lowercase before validation.                  |
| **Empty notification objects** | Feature not implemented—`notificationPreferences` does not exist in the module.                                                                                                 | Explicitly rejects `{}` with `"Notification preferences cannot be empty."` Also rejects non-boolean values, `null`, and arrays.                                    |
| **Boundary values**            | Username tested at 2 chars (too short) but max is 30, not 15. Password requires lowercase + uppercase + number (stricter than spec but different contract).                     | Username boundaries tested at 2, 15, and 16 chars. Password tested for length (< 8), missing uppercase, and missing number independently.                          |
| **Response on valid input**    | Returns `{ isValid: true, errors: {} }` with no sanitized `data` payload.                                                                                                       | Returns `{ success: true, data: { username, email, notificationPreferences } }` with sanitized values.                                                             |
| **Test coverage**              | 5 tests across 3 describe blocks—happy path, basic invalid fields, password mismatch.                                                                                           | 23 tests across 7 describe blocks covering sanitization, each validator in isolation, aggregated errors, and the full pipeline.                                    |


---



## Key Takeaway

Vague prompts produce *plausible* code quickly, but the output often solves a different problem than the one intended. Precise prompts—specifying inputs, constraints, output shape, library restrictions, and a verification step—cost slightly more upfront in prompt engineering but eliminate rework, reduce scope creep, and deliver tested, contract-compliant modules in a single pass.