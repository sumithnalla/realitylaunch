Please create the Google Sheet (with 3 tabs) in my Google Drive along with the complete Google Apps Script (`doPost`) and the updated frontend `fetch()` snippet for our website. Here are all the exact details from our codebase:

---

### 1. Spreadsheet & 3 Sheet Tabs + Lead Routing

Create 1 Google Sheet named **`RealtyLaunch Leads`** with these **3 tabs**:

1. **`Project Enquiries`**
   - **Source pages:** All individual project pages (`golden-heights-1.html`, `golden-heights.html`, `Balaji-enclave.html`, `arowana.html`, and future pages using `project-template.html`).
   - **Routing rule:** Route here when `Source` is a project name (or whenever `Project` / `Form Type` is present and `Source` is neither `"Contact Page"` nor `"Careers Page"`).
   - **Current `Source` values:** `"Golden Heights"`, `"Gupta's Golden Heights II"`, `"Balaji Enclave"`, `"Arowana"` (and new project names added later).

2. **`Contact Enquiries`**
   - **Source page:** `contact.html`
   - **Routing rule:** Route here when `Source === "Contact Page"`.

3. **`Channel Partners`**
   - **Source page:** `careers.html`
   - **Routing rule:** Route here when `Source === "Careers Page"`.

---

### 2. Exact Form Fields (Columns) per Tab

Please add `Timestamp` (formatted in IST `Asia/Kolkata`, e.g., `dd/MM/yyyy hh:mm a`) as the first column in every tab, followed by these exact form field names (`name="..."` attributes used in our HTML forms):

#### Tab 1: `Project Enquiries`
| Column | Form Field `name` | Notes |
| --- | --- | --- |
| Timestamp | *(auto-generated)* | Submission time in IST |
| Source | `Source` | Hidden field with project/page name |
| Project | `Project` | Hidden field with project name |
| Form Type | `Form Type` | `"Book a Site Visit"` or `"Schedule a Call"` |
| Name | `Name` | Required |
| Phone | `Phone` | Required, strictly 10 digits |
| Preferred Date | `Preferred Date` | Date input (`YYYY-MM-DD`) |
| Preferred Time | `Preferred Time` | Time input (`HH:MM`) |

#### Tab 2: `Contact Enquiries`
| Column | Form Field `name` | Notes |
| --- | --- | --- |
| Timestamp | *(auto-generated)* | Submission time in IST |
| Source | `Source` | Hidden field = `"Contact Page"` |
| Name | `Name` | Required |
| Phone | `Phone` | Required, strictly 10 digits |
| Email | `Email` | Optional |
| Preferred Date | `Preferred Date` | Optional (`YYYY-MM-DD`) |
| Preferred Time | `Preferred Time` | Optional (text, e.g. `10:30`) |
| Time Period | `Time Period` | `"AM"` or `"PM"` |
| Unit Type | `Unit Type` | Optional dropdown |
| Budget | `Budget` | Optional dropdown |
| Message | `Message` | Optional textarea |

#### Tab 3: `Channel Partners`
| Column | Form Field `name` | Notes |
| --- | --- | --- |
| Timestamp | *(auto-generated)* | Submission time in IST |
| Source | `Source` | Hidden field = `"Careers Page"` |
| Name | `Name` | Required |
| Phone | `Phone` | Required, strictly 10 digits |
| Email | `Email` | Required |
| City | `City` | Required |
| Company | `Company` | Optional |
| RERA No | `RERA No` | Optional |
| Experience | `Experience` | Dropdown (`Less than 1 year`, `1 – 3 years`, `3 – 5 years`, `5+ years`) |
| Partner Type | `Partner Type` | Dropdown (`Individual Agent`, `Brokerage / Firm`, `DSA / Associate`, `Other`) |
| Message | `Message` | Optional textarea |

---

### 3. Email Notifications (`Realtylaunch2025@gmail.com`)

Send an instant email alert to **`Realtylaunch2025@gmail.com`** via `MailApp.sendEmail` whenever a row is added, with clear dynamic subject lines:
- **Project Enquiries:** `[RealtyLaunch Lead] {{Form Type}} — {{Project}} ({{Name}})`
- **Contact Enquiries:** `[RealtyLaunch Lead] Contact Enquiry — {{Name}}`
- **Channel Partners:** `[RealtyLaunch Lead] Channel Partner Application — {{Name}} ({{City}})`

Include all submitted fields cleanly formatted in the email body (plus `Timestamp`). Also include a try/catch around `MailApp.sendEmail` so that even if email quota is hit, the lead is still saved to the sheet and returns success.

---

### 4. Website Platform & Frontend Integration Requirements

- **Platform:** Plain static **HTML + Vanilla CSS + Vanilla JavaScript** (no framework, no backend).
- **Spam protection:** Ignore submissions if the hidden honeypot `_honey` field has a value.
- **CORS & Response format:**
  - Google Apps Script Web Apps block `Content-Type: application/json` CORS preflight requests in browsers unless sent as `text/plain;charset=utf-8` or `application/x-www-form-urlencoded` / `FormData`. Please write `doPost(e)` to parse `e.postData.contents` (JSON sent with `Content-Type: text/plain;charset=utf-8` OR `e.parameter` from `FormData`) so there is no CORS failure and we still get a readable JSON response:
    ```json
    { "success": true }
    ```
    (And `{ "success": false, "error": "..." }` on error.)
- **Existing frontend behavior to preserve in the JS snippet:**
  - Strict 10-digit mobile number validation (`/^[0-9]{10}$/`) on `Phone` before submitting.
  - Disable the submit button (`btn.disabled = true`) with our loading spinner (`<span class="btn-spinner" aria-hidden="true"></span> Sending…`) until success or failure.
  - Only redirect to `thanks.html` when `res.ok && res.success === true`. On failure, re-enable the button and display the inline `.form-error` message.
