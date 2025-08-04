# rules.md

## ✅ Project Rules & Team Conduct – nepCscore Android App

This document defines the **core rules** and expectations for all contributors working on the **nepCscore** native Android app using Firebase. All developers, designers, QA, and contributors must follow these rules to ensure quality, collaboration, and consistency.

---

## 1. 📦 Project Structure & Standards

- **Do not modify folder structure** without team consensus.
- Follow **MVVM architecture** strictly.
- Use **Kotlin** only. No Java code is permitted in this repository.
- Use **Jetpack Compose** unless otherwise stated in a specific task.
- Use **Hilt** for dependency injection across all modules.
- UI files must be organized by role (`fan`, `player`, `organizer`, `shared`).

---

## 2. 📄 Naming Conventions

- Use **camelCase** for variables and functions.
- Use **PascalCase** for classes, files, and components.
- Keep file names descriptive and relevant to functionality.
- All UI components must have names that reflect their screen and purpose (e.g., `FanMatchCard.kt`, `PlayerStatForm.kt`).

---

## 3. 🧪 Code & Testing

- All features must include **unit tests** or **UI tests** before merging.
- Use Firebase Emulator Suite when working with Firestore or Auth locally.
- Test on low-end Android devices or emulators before PR submission.
- Ensure **no hardcoded text** — use `strings.xml` for all user-facing text.

---

## 4. 📂 Commit Guidelines

- All commits must follow this format:  
[TYPE] Short description (Issue #optional)
- Example:  
  ```
  [Feature] Add fan leaderboard screen (#34)
  [Fix] Correct calendar formatting bug
  ```
- Valid types: `[Feature]`, `[Fix]`, `[Refactor]`, `[UI]`, `[Docs]`, `[Test]`

---

## 5. 📋 Branching Rules

- Always work on **feature branches** (never directly on `main` or `dev`).
- Use branch naming convention:  

role/feature-name
- Examples:  
  `fan/match-poll-ui`, `organizer/live-scoring`, `shared/profile-update`

- All feature branches must be merged via **Pull Request** with reviewer approval.

---

## 6. 🗃 Changelog Requirement

> **All work must be documented in `changelog.md` before merging.**

- Every new feature, update, fix, or UI addition **must be logged** in the `changelog.md` file under the appropriate date.
- Follow this format in the changelog:
[YYYY-MM-DD]
[Added] Fan dashboard screen

- PRs without an updated `changelog.md` **will be rejected.**

---

## 7. 🧭 Task Assignment & Discipline

- Only take tasks assigned to your name in the project tracker.
- If you complete a task, **move it to “Ready for Review”** and request PR review.
- Do not assign yourself critical tasks without discussing with the lead.
- Always keep your branch synced with the latest from `dev`.

---

## 8. 🔐 Firebase Usage

- Never commit real Firebase API keys. Use `.env` or local build config.
- Use **security rules** when testing with Firestore; never disable rules for speed.
- Keep mock data separated from live data when testing.

---

## 9. 🌐 UI/UX Integration

- Follow the Figma or provided wireframes precisely.
- Do not create new UI variations unless approved by the design lead.
- Accessibility standards must be followed (touch targets, readable text, etc.).
- Keep UI components reusable and isolated per role when possible.

---

## 10. 🤝 Communication & Updates

- Use your team communication channel to:
- Ask for help early
- Blockers or delays
- Clarify UI or architecture
- Push code **at least once a day** if working on active tasks.
- Weekly syncs may require **demo-ready UI** even for backend-incomplete screens.

---

## 📌 Summary

| Must Do | Must Not Do |
|---------|-------------|
| Follow MVVM & naming rules | Push directly to `main` or `dev` |
| Update `changelog.md` | Leave commits undocumented |
| Test before PR | Submit unreviewed features |
| Respect UI flow per role | Combine unrelated logic into shared screens |
| Use FCM/Firestore according to rules | Hardcode strings or sensitive keys |

---

> **This file must be read and followed by all contributors. Failure to comply may result in rejection of pull requests or removal from assigned tasks.**


[Updated] Match creation form with validation

[Fixed] Profile image upload crash

