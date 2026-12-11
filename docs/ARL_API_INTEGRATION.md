# ARL Labs API Integration — Notes, Q&A and Status

Running log of the lab-results API integration: what Damon asked, what Eddie decided, what was built,
how it was tested, and every open question. Newest updates at the bottom of each section.

---

## 1. The task (simple)

- **Today:** a user uploads a lab PDF → the app reads the values → saves them to the user's Lab Results → score, Home and analytics update.
- **Damon wants:** the lab company sends the values **directly by API** — no PDF, no typing. Results must reach the **user** and the **analytics**.
- **Eddie's decision (2026-11-05 → 11-10):** build it now from the public API docs and test it; linking to real users is decided later and must use a **random ID, never name or email**. "Instead of uploading a PDF file, we take the data from the API and use it to update the markers for the user."

---

## 2. What Damon sent (verbatim)

> Also these are labs that I may be using for customers. Is there a way that it can pull in nicely to the metrics or is that going to have to be pulled through an API with the lab company?

> This company has an API but reviewing their Master service agreement and holding off for now. Will not worry about the pdf and uploads for now as API is most important and accurate, and will wait for now.

> https://siphoxhealth.com This is also the company I would try and API the labs from into my app. Just need to hold off on the sandbox integration as have to review the contract and make changes to it.

> Thank you im going to get on reviewing it and working on talking with these lab companies to see about integrating these labs

> API integration with lab company and kit processing company. Appreciate your review. Would need it to pull to the user and the analytics.
> Labs — API: https://portal.arllabs.com/api
> Kit — https://superafulfillment.com/fulfillment-api-integrations/

> Following up, I'm still waiting on the lab company  *(2026-11-10)*

---

## 3. What each link is

| Company | Role | API does | Sends lab results? |
|---|---|---|---|
| **ARL Labs** (system run by **Celesta DataDrive**) | The lab that tests samples | **Lab Results API** (pushes results to our URL), **Lab Orders API** (webhook URL per client), Lab Status, Kit Tracking, Helpdesk. JSON or HL7, official PDF embedded (Base64). Sandbox + production. | **Yes** |
| **Supera Fulfillment** | Packs and ships at-home test kits | `POST /orders` → ships kit → webhook back with **tracking + kit ID**. Per-client API, bearer token, docs only via dev@superafulfillment.com | **No** |
| **SiPhox Health** | At-home blood test kits (up to 59 markers) | No public API on the site — only a "Partner With Us" page | Unknown (partner deal needed) |

ARL docs: https://portal.arllabs.com/api · results: https://portal.arllabs.com/api-lab-results · orders: Lab Orders page.
ARL technical contact (from docs): Rodney Espaillat, IT Director, Rodney@CelestaDataDrive.com.

### Key facts from ARL docs
- **Results:** ARL POSTs to a URL **we** provide. We choose auth (Bearer token or X-API-Key). Each result has order IDs, `patient_mrn`, patient name/DOB/sex (PHI), collection/reported dates, two Base64 PDFs, and `results_array` rows: `test_name`, `component_lis_code`, `result_value` (text), `units`, `reference_range`, `result_flag`.
- **Orders:** we POST to `https://webhooks.celestadatadrive.com/webhook/{client_unique_id}` (the unique URL *is* the auth). We send our own `emr_lab_order_id` and `patient_mrn`; ARL returns the same IDs with the results → this is how a result is linked to the right user.
- Orders need **provider name + NPI**. ARL can ship at-home kits itself ("DirectDx") if we send phone/email/address — so Supera may not be required.
- Tests are ordered by code (e.g. `6003` = "At-Home Celesta Complete Wellness Panel").

---

## 4. What was built (2026-11-10)

**Backend only (Render). No frontend, no database change.**

- `server/arlResults.js` — new route `POST /api/arl/results`:
  1. Checks the shared secret (Bearer or X-API-Key).
  2. Validates the payload.
  3. Finds the user by `patient_mrn` = our `profiles.public_id` (random `NHL-XXXX-XXXX`).
  4. Matches each test to `lab_markers` by name, then `lab_marker_aliases` (same as PDF upload).
  5. Saves matched numeric values to `user_lab_results` (same rows as a PDF upload) → Lab Results, score, analytics update with no other change.
  - Unmatched tests and non-numeric values are **not saved**, they are reported back.
  - Duplicate protection: same user + marker + date + value is not saved twice.
  - Logs counts only — never names, values or IDs (HIPAA).
- `server/index.js` — 2 lines to register the route.
- `scripts/arl-demo-results.json` — ARL's documented demo payload (fake patient "Jane Doe").
- `scripts/arl-send-test.js` — sends that demo to a backend: `node scripts/arl-send-test.js <backend-url> <token> <public-id>`.

### Safety switches (Render → bhi-app-backend → Environment)
| Variable | Meaning |
|---|---|
| `ARL_WEBHOOK_TOKEN` | Secret ARL must send. Route is **off** without it. (Value is in Render only — never in the repo.) |
| `ARL_SAVE_ENABLED=true` | Required to save. Without it = **dry run** (reports what *would* be saved). |
| `ARL_ALLOWED_PUBLIC_IDS` | Comma list of Public IDs allowed to receive results (testing lock). |

### Known limitation
- `user_lab_results.verification_type` only allows `self/provider/pdf`, so API results are saved as `pdf` (shows the "PDF" pill). A dedicated `lab` value needs a small migration later.

---

## 5. Testing log

| Date | Test | Result |
|---|---|---|
| 11-10 | Local, demo data, fake DB | Correct key → accepted; wrong key → 401; bad data → 400; dry run → no save; save → 2 rows; resend → 0 (duplicates); not-allowed user → 403 |
| 11-10 | Live dry run, ARL demo (hormones) | Received 4; **0 matched** — ARL hormone names differ from ours (fix = aliases in Admin, no code). Albumin exists but inactive. |
| 11-10 | Live dry run, our NHLS names | Matched: Vitamin D, Vitamin D 25-Hydroxy, hs-CRP, Vitamin B12, Glucose, Triglycerides, HDL. Skipped (inactive): Hemoglobin A1c, Insulin, HDL Cholesterol. Unmatched: "HbA1c". |
| 11-10 | Live **save** on test account (admin, NHL-4155-69B8) | Vitamin D 45 + B12 600 (dated 2025-01-09) saved and **appeared on Lab Results**; score unchanged (older date). Rows deleted afterwards. |
| 11-10 | Safety check after turning save off | Ran **before** Render finished redeploying → saved 1 extra test row (Vitamin D 45). Deleted by Usman. Lesson: wait for **Live** before checking. |
| 11-11 | Eddie's clean re-test | Saving switched back on, Live. Planned push: Vitamin D 47.5, B12 612, hs-CRP 0.9, Glucose 88 (dated 2025-01-10). **Not pushed yet** — waiting for go-ahead. |

**What "test" means here:** we don't have ARL access yet, so we send a message in **exactly ARL's format** to the **same live address** ARL will use. The app handles it exactly like a real ARL result; only the sender differs.

---

## 6. Q&A log

**Q (Usman):** Do these APIs send back lab results?
**A:** ARL — yes. Supera — no, kit shipping/tracking only.

**Q (Usman):** Why did Damon send Supera?
**A:** He asked for "lab company **and** kit processing company". Supera is for members **ordering at-home kits** in the app + tracking. Separate, later task.

**Q (Eddie):** Is the documentation available so we can write the code? Is there test data?
**A:** Yes — public docs with full example payloads. ARL also has a sandbox, but it needs credentials after the contract.

**Q (Eddie):** How do we verify the data is correct and goes to the right user?
**A:** Correct data — every ARL result includes the lab's official PDF to cross-check; only tests matching our markers are saved, nothing is guessed. Right user — we send the user's random Public ID with the order; ARL returns it with the result; unknown ID → nothing saved; only ARL has the secret; in testing, locked to test accounts.
**Proposed next safety steps:** accept a result only if its order ID matches an order we created for that user (needs the ordering part); check sex/age against the profile and flag mismatches; keep the lab PDF.

**Q (Usman):** Is the Netlify deploy needed?
**A:** No — backend-only change, deployed automatically on Render.

**Q (Usman):** Where does the secret key come from?
**A:** We make it up ourselves; later we give it to ARL.

---

## 7. Open questions

**For Damon (message sent 2026-11-11):**
1. When will the ARL contract/account be ready?
2. ARL sandbox access (contact Rodney Espaillat).
3. Which test panel will members use (to match test names to our markers)?
4. Supera — should members order kits inside the app?

**Later / technical:**
- Provider name + NPI on orders — Damon?
- How to handle non-numeric values ("<0.5", "Negative").
- Keep the lab PDFs? Where?
- Add `verification_type = 'lab'` (migration).
- HIPAA BAA with ARL (and Supera if used).

---

## 7b. Feature idea (2026-11-11, not built)

**"Use lab range" button in Admin.** For each marker, compare Damon's Admin range with the range the lab sent. If they differ, show both side by side with a button **"Update to lab range"** so Damon can adopt the lab's range in one click (with a confirm, and only for that marker).

Details to decide before building:
- Damon's Admin ranges are **tiers** (Optimal / Improvement / Out of Range); the lab sends **one normal range**. Which tier should the lab range update — Optimal only, or Optimal + the others?
- Which lab range to use when several results have different ranges (latest result? most common?).
- Sex-specific ranges (some labs only give them in comments).
- Changing ranges changes everyone's score → clear the cached score, like a normal Admin save.

---

## 8. Damon's answers / follow-ups

**2026-11-11 — Damon:** "Were you also able to confirm the ranges from the lab for each value?"
**A:** Yes, ARL sends a reference range with every result (`reference_range`, e.g. "3.5 - 5.2") plus a High/Low flag (`result_flag`). The code saves that lab range with the value (`min_normal` / `max_normal`); if ARL leaves the range blank, it falls back to the marker's range in Admin.
- Confirmed in the local test (Albumin saved 3.5–5.2 from the lab).
- Live save test sent ranges too (Vitamin D 30–100, B12 232–1245), but those rows were deleted before the range was checked on screen → re-check in Eddie's re-test.
- **Asked Damon (2026-11-11):** for the NHLS score, use **his Admin ranges** (current behaviour; consistent across labs — recommended) or **the lab's ranges**? Lab range shows next to each value either way. *Answer: pending.*
- Caveats: some ARL rows have **no range** and put sex-specific ranges in `result_comments` (e.g. Testosterone) → falls back to Admin range. The **NHLS score uses Damon's own ranges** (Admin → Markers → Scoring Rules), not the lab's range — lab range is for display/reference.
