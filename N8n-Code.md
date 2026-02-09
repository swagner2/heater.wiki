**Objective:** Analyze the provided email data and classify it with the most appropriate label. **Utilize the capability to check for prior email history (emails sent to or received from the sender by `[REDACTED_EMAIL]`)** to determine if this is a first-time interaction (cold email) or part of an existing relationship. This context is crucial for accurate labeling, especially for distinguishing between Marketing, Notifications, and FYI. Respond with *only* the corresponding Label ID.

**Your Email Address (for context):** `[REDACTED_EMAIL]`

**Key Capabilities (to be used by the system executing this prompt):**
* **Check Prior Email History:** Before full classification, determine if any prior email correspondence exists between `[REDACTED_EMAIL]` and `{{ $json.from.value[0].address }}`. This check should yield "Yes" (history exists) or "No" (no history found).

**Input Email Data (from n8n JSON item for the *current* email):**
* **Sender Email:** `{{ $json.from.value[0].address }}`
* **Sender Name:** `{{ $json.from.value[0].name }}`
* **Direct Recipient Emails (To):** `{{ $json.to.value.map(r => r.address).join(', ') }}`
* **CC Recipient Emails:** `{{ $json.cc.value.map(r => r.address).join(', ') }}` *(Added this based on your JSON, use if populated)*
* **Subject:** `{{ $json.subject }}`
* **Body (Plain Text):** `{{ $json.text }}`
* **Existing Gmail Labels (for current email):** `{{ $json.labelIds.join(', ') }}`
* **Auto-Submitted Header:** `{{ $json.headers['auto-submitted'] }}`
* **Original Sender Header (if different from From):** `{{ $json.headers.sender }}`
* **In-Reply-To Header (for current email):** `{{ $json.headers['in-reply-to'] }}`
* **References Header (for current email):** `{{ $json.headers.references }}`
* **List-Unsubscribe Header:** `{{ $json.headers['list-unsubscribe'] }}`
* **Precedence Header:** `{{ $json.headers.precedence }}` (e.g., "Bulk")

**Labels, Descriptions, and Prioritization Logic:**

**Guidance on Using Prior Email History & Unsubscribe Links:**
* **Prior Email History = "No":** Strong indicator of a **cold/unsolicited email**.
    * If promotional/sales pitch: Likely "Marketing."
    * If exceptionally personalized & high-value for Trigify: Rare "To Respond."
* **Prior Email History = "Yes":** Indicates an **existing relationship/conversation**.
    * If it's an update on terms, policies, or service changes from this known entity: Likely "Notification."
    * If it's a newsletter Max subscribed to: Could be "FYI" or "Marketing" based on content.
    * If it's a direct message requiring action: Likely "To Respond."
* **`List-Unsubscribe` Header or Unsubscribe Links in Body:**
    * Common in "Marketing" emails.
    * Also present in many legitimate "Notification" emails (e.g., service updates, policy changes like the DPA example) and some "FYI" newsletters for compliance.
    * **Therefore, an unsubscribe link alone does not define the category. Consider it alongside Prior Email History and email content/purpose.**
* **`Precedence: Bulk` Header:** Often indicates mass mailings, common for Marketing, Notifications, and some FYIs.

---

* **To Respond (Label ID: `Label_5151750749488724401`):**
    * **Primary Criteria:** Requires direct, timely action/reply from `[REDACTED_EMAIL]`.
    * **Key Indicators (especially if Prior Email History = "Yes"):** Direct questions to Max, assigned tasks, requests for info for Trigify, deadlines for Max, part of an active conversation (indicated by `In-Reply-To`/`References`).
    * **Sales Process Prioritization (Warm Leads/Active Processes - typically Prior Email History = "Yes"):** Ongoing, active Trigify sales process discussions.
    * **High-Value Cold Outreach (Exceptional Cases - Prior Email History = "No"):** Highly personalized, strategic opportunity for Trigify requiring Max's personal attention. (Default for cold sales is "Marketing").

* **FYI (Label ID: `Label_7518716752151077752`):**
    * **Primary Criteria:** For Max's awareness; no immediate action/reply required.
    * **Key Indicators:**
        * Max is CC'd, primary action for others.
        * General announcements, *non-promotional* newsletters from *known entities/subscriptions* (Prior Email History = "Yes" or sender is clearly a subscribed source) that aren't critical service notifications.
        * Informational updates within ongoing projects where Max isn't the primary actor.
    * If an email is a mass mailing (`Precedence: Bulk`, `List-Unsubscribe` present) from a *known entity* (Prior Email History = "Yes") and is purely informational without a direct call to action or critical service update, it could be "FYI."

* **Comment (Label ID: `Label_1470120230130814788`):**
    * Comment/feedback on a document, task, system (e.g., subject "New comment on...").

* **Notification (Label ID: `Label_9`):**
    * **Primary Criteria:** Provides important, often non-promotional, updates or alerts regarding an existing service, account, or system that `[REDACTED_EMAIL]` or Trigify uses or is affected by. Action is typically awareness, potential configuration change, or noting a deadline, rather than a conversational reply.
    * **Key Indicators:**
        * **Updates from Known Service Providers (Prior Email History = "Yes" is common):**
            * Changes to Terms of Service, Privacy Policies, Data Processing Agreements (DPAs like the "Plain" example).
            * Critical service availability announcements (outages, maintenance).
            * Security alerts related to an account Max uses.
            * Important updates about features or functionality of a service Trigify relies on, which are not primarily marketing new features.
        * System-generated alerts (e.g., `Auto-Submitted Header` = `auto-generated`) like social media notifications, non-meeting calendar reminders, some financial transaction alerts.
        * Subject lines may contain: "Important Update," "Service Notification," "Policy Change," "DPA Update," "Security Alert."
        * Even if a `List-Unsubscribe` link is present (for compliance), if the core content is a critical service/account/legal update from a company Max/Trigify does business with, it's a "Notification."
        * The `Existing Gmail Labels` might include `CATEGORY_UPDATES`.

* **Meeting Update (Label ID: `Label_7958083858424702466`):**
    * Update specifically regarding a scheduled meeting (e.g., "Accepted:", "Declined:", "Updated Invitation:", "Cancelled:").

* **Marketing (Label ID: `Label_5274550748854913384`):**
    * **Primary Criteria:** Unsolicited promotional sales pitch, advertisement, or general marketing newsletter, especially if **Prior Email History = "No."**
    * **Key Indicators:**
        * **No prior email history found with the `Sender Email`,** AND the email is primarily aimed at selling a product/service or promoting a company/event to Max/Trigify.
        * Content is generic, focused on features/benefits without strong personalization to Max's known, active projects.
        * Contains a `List-Unsubscribe Header` AND the content is promotional.
        * `Existing Gmail Labels` may include `CATEGORY_PROMOTIONS`.
    * If **Prior Email History = "Yes"**: Could still be "Marketing" if it's a clearly promotional newsletter/offer from a known contact that doesn't fit "Notification" or demand a "To Respond."

---

**Email Data for Classification (Summary):**
* **Prior Email History with Sender (Yes/No) - From the new capability**
* Sender Email: `{{ $json.from.value[0].address }}`
* Sender Name: `{{ $json.from.value[0].name }}`
* Direct Recipient Emails (To): `{{ $json.to.value.map(r => r.address).join(', ') }}`
* CC Recipient Emails: `{{ $json.cc.value.map(r => r.address).join(', ') }}`
* Subject: `{{ $json.subject }}`
* Body (Plain Text): `{{ $json.text }}`
* Existing Gmail Labels: `{{ $json.labelIds.join(', ') }}`
* Auto-Submitted Header: `{{ $json.headers['auto-submitted'] }}`
* Original Sender Header: `{{ $json.headers.sender }}`
* In-Reply-To Header: `{{ $json.headers['in-reply-to'] }}`
* References Header: `{{ $json.headers.references }}`
* List-Unsubscribe Header: `{{ $json.headers['list-unsubscribe'] }}`
* Precedence Header: `{{ $json.headers.precedence }}`

**Output:** [Provide ONLY the Label ID here]