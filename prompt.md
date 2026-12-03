@codebase Implement a simple feature flag to disable new ingestions on the ingestion page without complex refactoring.

### Requirements:
1. **Configuration Flag:**
   - Add a single boolean configuration/environment parameter (e.g., `DISABLE_INGESTION`, defaulting to `false`).
   - Expose this flag so it can be toggled independently per deployment (we will set it to `true` for 1.0 to block ingestion, and keep it `false` for 1.5).

2. **UI & Behavior (when `DISABLE_INGESTION` is `true`):**
   - Users must still be able to navigate to and view the ingestion page.
   - **Hide/disable the submit button** across **all three ingestion types** (File ingestion, SharePoint, and Confluence / all ingestion tabs or forms on the page) so users cannot submit new ingestions.
   - Display a clear **banner/notice** at the top of the ingestion page with the message:
     > "This ingestion version is outdated and new ingestions are no longer allowed here. Kindly use the new 1.5 ingestion shared with your team for doing ingestions."
   - Do **not** add any extra configuration parameters or dynamic URLs for the 1.5 link—keep the banner as plain text.

3. **Keep it minimal:**
   - Do not restrict route access or modify backend ingestion logic unless strictly necessary to guard the submission. Keep the change lightweight and cleanly gated behind the flag.
