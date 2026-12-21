# farmer.com — Farm Worker Enrollment & Hiring

> **Self-Contained Farm Worker Enrollment Web App (`index.html`)**
> Enables agricultural workers to enroll with skills, expected monthly salary (`₹`), contact details, and profile photo preview, persisted locally in browser `localStorage`.

---

## 1. Project Overview & Implemented Features

Verified directly against `index.html`:

- **Worker Enrollment Form (`#enroll-section`):** Captures full name, age (`18`–`80`), Indian phone pattern (`^(\+91)?[\s-]?[0-9]{10}$`), email, address, work skills, expected monthly salary (`₹1,000`–`₹1,00,000`), and photo upload (`FileReader` data URL preview).
- **Available Workers Directory (`#workers-section`):** Renders enrolled worker cards using safe DOM creation (`createTextNode`), with a **Clear All Enrollments** confirmation button.
- **Client-Side Persistence:** Saves and loads worker records under `localStorage` key `farmwork_india_workers`.
- **Accessibility:** Includes ARIA attributes (`aria-controls`, `aria-expanded`, `aria-current`, `aria-live`), focus outlines, and keyboard-focusable cards.

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    User["User Browser"] --> HTML["index.html\n(Inline HTML + CSS + JS)"]
    HTML --> Form["Enrollment Form\n+ Constraint Validation + FileReader"]
    Form --> LS[("localStorage\n'farmwork_india_workers'")]
    LS --> Cards["renderWorkersList()\n(createElement + createTextNode)"]
```

### Technology Stack

- **HTML5**, inline **CSS3**, inline **Vanilla JavaScript** (`index.html`)
- **Browser APIs:** `localStorage`, `FileReader`, HTML5 Constraint Validation API
- `style.css` contains only a Google Fonts `@import` and is not currently linked from `index.html`.

---

## 3. Project Structure

```text
worker/
├── README.md      # Project documentation
├── index.html     # Complete self-contained application
└── style.css      # Unlinked Google Fonts @import file
```

---

## 4. How to Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/Tejaswini-2006/worker.git
cd worker

# 2. Open index.html in any browser, or serve locally:
python -m http.server 8000
```

---

## 5. Security, Privacy & Scalability

- **Security:** Client-side only with no backend, auth, or secrets. Text fields are rendered safely via `document.createTextNode()` (mitigating XSS).
- **Privacy & Quota Limitation:** Worker phone numbers, emails, addresses, and base64-encoded photos are stored unencrypted in browser `localStorage` (~5 MB per-origin quota). Before deploying publicly, move records to a secured backend database with consent/privacy controls, authentication, and cloud image storage.
- **Feasibility:** Zero-setup static app well suited for prototyping and GitHub Pages demos.

---

## 6. Future Scope

- Add search/filter controls by skill, location, and expected salary.
- Add edit/delete controls per worker entry and client-side image compression before saving.
- Migrate to a backend API + database + object storage with proper authentication and privacy protections.
- Remove unused `style.css` or split inline styles/scripts into dedicated files.

---

## 7. Contributing

1. Fork the repository and create a branch (`git checkout -b feature/your-feature`).
2. Test validation rules, enrollment persistence across reloads, and the Clear All flow.
3. Open a pull request describing your changes.

---

## 8. Repository & License

- **Repository:** https://github.com/Tejaswini-2006/worker
- **License:** No `LICENSE` file is currently present in the repository.
