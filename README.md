BriefReady – No-Guess Client Scope & Brief Clarifier

Team Neural Nomads (B. Kanishka & Vaishnave.S) | Round 3 Finale Submission

BriefReady is a web application designed to help freelancers, designers, and developers understand client requirements more clearly. Sometimes, client messages can be confusing or leave out important details. BriefReady helps organize those messages, identify unclear requirements, and highlight the information that still needs confirmation.

It also keeps track of changes when clients provide additional details, making it easier to compare the original brief with updated versions.

«No Login or Demo Account Needed: BriefReady works directly in the browser. There is no need for a backend server, user authentication, or external AI API keys.»

---

Live Demo

- Live App: [PASTE YOUR GITHUB PAGES URL HERE]
- Quick Judge Test: Open the application, choose any of the four sample briefs (Cafe Website, Mobile App MVP, E-Commerce Store, or Brand Identity), and click Analyze Brief to see how it works.

---

How to Run Locally

BriefReady does not require any package installation, build process, or environment variable setup.

1. Clone the repository:
   
   git clone [PASTE YOUR GITHUB REPO URL HERE]
cd [YOUR-REPO-FOLDER-NAME]

2. Open "index.html" directly in your browser.

3. Alternatively, run a local server:
   
   python3 -m http.server 8080

4. Open "http://localhost:8080" in your browser.

Note: Tailwind CSS and Google Fonts are loaded through CDNs, so an internet connection is recommended for the complete styling.

---

Features

- Works directly in the browser without requiring login or a backend.
- Includes four ready-made sample briefs: Cafe Website, Mobile App MVP, E-Commerce Store, and Brand Identity.
- Automatically identifies the project domain and analyses the given brief.
- Calculates a clarity score and highlights unclear or potentially risky terms.
- Extracts important details using exact quotes from the client's message instead of making assumptions.
- Marks missing information as "To be confirmed".
- Recognizes different currency formats, budget amounts, tentative requirements, deadline references, and conflicting options.
- Allows users to edit the extracted scope and updates the summary accordingly.
- Supports adding client replies and merging new information into the existing brief.
- Maintains different versions of the brief (v1 → v2+) to track changes.
- Allows users to compare two versions and identify what has changed.
- Preserves custom follow-up messages even when the page is updated.
- Supports downloading reports in Markdown (.md) and JSON (.json) formats.
- Includes clipboard copy functionality with a fallback option.
- Saves previous briefs in browser storage using localStorage ("briefready_history_v3").
- Supports deleting individual or multiple saved briefs.
- Uses inline modals instead of browser popup prompts.
- Includes mobile-friendly Home and History pages with keyboard accessibility and easy-to-use controls.

---

Round 3 Improvements (Compared to Round 2)

1. Improved Brief Analysis Across Multiple Domains

The analysis is no longer limited to basic website requirements. It now supports four different project domains and handles more variations in budget formats, currencies, tentative requirements, deadlines, and conflicting client choices.

2. Version Tracking and Comparison

Added "createSnapshot()" and "renderVersionDiff()" to save different versions of a brief. Users can compare any two versions and see which previously missing details have been confirmed and which new requirements have been added.

3. Better Export Options and Accessibility

Added Markdown and JSON file downloads, improved clipboard support, and inline modals. Navigation and accessibility were also improved through skip-to-content links, ARIA attributes, keyboard focus indicators, and mobile-friendly input sizes.

Project Scope Decision: We decided to remove the chatbot tab planned during Round 1 and the serverless LLM approach. Instead, we focused on making BriefReady a simple, predictable tool with two main sections: Home and History.

---

Architecture

- Application Structure: The entire application is contained in a single "index.html" file. It includes the HTML structure, CSS styling, brief analysis logic, scope extraction, version comparison, export functions, and local storage management.
- No External Runtime APIs: All client messages and analysis remain within the user's browser.
- Browser Features Used: localStorage for saving briefs, Blob and URL.createObjectURL for file downloads, navigator.clipboard for copying text (with an execCommand fallback), and ARIA/focus management for accessibility.

---

Testing and Known Limitations

We tested the application manually by going through its different features in both the Home and History sections.

The following areas were checked:

- Handling empty brief inputs and empty client replies.
- Preventing accidental repeated clicks during analysis and reply merging.
- Editing extracted information and changing status values.
- Checking whether saved briefs remain available after refreshing the page.
- Testing all four sample briefs.
- Merging client replies and creating new versions (v1 → v2+).
- Comparing different versions of a brief.
- Downloading Markdown and JSON files.
- Testing clipboard copy functionality.
- Deleting individual briefs and selecting multiple briefs for deletion.
- Checking the layout on smaller mobile screens (360px–412px) and testing keyboard navigation.

Known Limitations

- The project currently does not include an automated unit testing or CI test suite, or a formal external user testing study.
- Since the analysis uses predefined rules and patterns, it may not recognize unusual wording, spelling mistakes, sarcasm, or complicated budget descriptions. Such details may remain marked as "To be confirmed".
- Tailwind CSS and Google Fonts depend on external CDNs, so some styling may not load properly without an internet connection.
- When a client reply is merged, a new version is created. However, manual edits update the latest version instead of creating a separate snapshot for every small change.
- Saved briefs are stored locally in the browser. They are not automatically synced across different devices or browsers.

---

Roadmap

Phase 1 – Next 2–4 Weeks

- Add support for more project types, including UI/UX design sprints, SEO/content retainers, and SaaS MVPs.
- Introduce a cleaner print-friendly and PDF-ready brief view.

Phase 2 – Months 2–3

- Add JSON snapshot import and export for easier sharing between clients and project managers.
- Introduce immutable edit-log snapshots to maintain a more detailed history of changes.

Phase 3 – Month 3 Onwards

- Explore optional shared workspaces for collaboration.
- Make the application more suitable for offline use by bundling required assets locally and reducing CDN dependencies.

---

Team

- B. Kanishka – Team Neural Nomads
- Vaishnave.S – Team Neural Nomads
