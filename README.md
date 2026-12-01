# MedLex AI ⚖️🩺

> An open-source AI trainer that helps medical students practice making **legally sound decisions** under the legislation of the Republic of Kazakhstan.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Dependabot](https://img.shields.io/badge/Dependabot-enabled-brightgreen.svg)](.github/dependabot.yml)
[![SDG 3](https://img.shields.io/badge/SDG-3%20Good%20Health-4C9F38.svg)](https://sdgs.un.org/goals/goal3)
[![SDG 4](https://img.shields.io/badge/SDG-4%20Quality%20Education-C5192D.svg)](https://sdgs.un.org/goals/goal4)
[![SDG 16](https://img.shields.io/badge/SDG-16%20Justice-00689D.svg)](https://sdgs.un.org/goals/goal16)

---

## Table of Contents
1. [Project Description](#1-project-description)
2. [Problem & Solution](#2-problem--solution)
3. [SDG Alignment](#3-sdg-alignment)
4. [DPG Alignment](#4-dpg-alignment)
5. [Target Users & Value Proposition](#5-target-users--value-proposition)
6. [Market & Competitor Analysis](#6-market--competitor-analysis)
7. [Features](#7-features)
8. [Tech Stack & Architecture](#8-tech-stack--architecture)
9. [How to Use](#9-how-to-use)
10. [API Overview](#10-api-overview)
11. [Configuration](#11-configuration)
12. [Documentation](#12-documentation)
13. [How to Contribute](#13-how-to-contribute)
14. [License](#14-license)
15. [AI Usage Disclosure](#15-ai-usage-disclosure)

---

## 1. Project Description

**MedLex AI** is an educational web application. A student receives a realistic medical-legal scenario (a *case*), answers a multiple-choice question and two open-ended questions, and gets AI-generated feedback with references to the legislation of the Republic of Kazakhstan (e.g. the Healthcare Code).

Each case follows a standard workflow:

| Step | Description |
|------|-------------|
| Case situation | Realistic medical-legal scenario |
| Multiple-choice task | Validation of a legal rule |
| 2 open-ended questions | Deeper legal analysis |
| Feedback & scoring | AI evaluation + citations of RK law |

An **AI Tutor** module additionally answers legal questions interactively.

## 2. Problem & Solution

**Problem.** Medical students and young doctors in Kazakhstan are rarely trained to apply medical law in practice. Legal knowledge is taught theoretically, legal texts are hard to navigate, and there are almost no open, interactive tools localized to Kazakhstan's legislation. Legal mistakes in clinical work can harm both patients and doctors.

**Solution.** MedLex AI turns legal norms into practice: scenario-based cases, automatic semantic evaluation of free-text answers by an LLM, and a tutor grounded in the stored text of national legislation (retrieval of context from a database of laws). Source code and case data are open, so universities and contributors can extend and verify them.

## 3. SDG Alignment

| SDG | How MedLex AI contributes |
|-----|---------------------------|
| **SDG 4 – Quality Education** (main) | Accessible, interactive, practice-based legal education for medical students |
| **SDG 3 – Good Health & Well-being** | Better legal awareness of future doctors → safer patient care and respect for patient rights |
| **SDG 16 – Peace, Justice & Strong Institutions** | Easier access to understanding national law and its application |

## 4. DPG Alignment

MedLex AI is designed against the [Digital Public Goods Standard](https://digitalpublicgoods.net/standard/):

| DPG indicator | Our approach |
|---------------|--------------|
| SDG relevance | SDG 3, 4, 16 (see above) |
| Open license | MIT License (`LICENSE`) |
| Clear ownership | Maintained by the MedLex AI team (see repository contributors) |
| Platform independence | Open stack (Python/Django, Angular, SQL database); LLM provider is replaceable via OpenRouter configuration |
| Documentation | This README, API documentation, `CONTRIBUTING.md` |
| Mechanism for extracting data | REST API with JSON; case data stored in a standard relational database |
| Adherence to privacy & applicable laws | Minimal personal data, JWT auth, no secrets in the repository (see [Configuration](#11-configuration)) |
| Adherence to standards & best practices | REST, JWT, OAuth 2.0 (Google Sign-In), semantic versioning |
| Do no harm by design | Platform is **educational only** and is not legal advice; AI answers must cite sources and are shown with a disclaimer |

## 5. Target Users & Value Proposition

**Users:** medical students, residents and young doctors in Kazakhstan; medical-law lecturers; universities.

**Value proposition:** *practice medical law like a clinical case* — instant, personalized feedback with citations of Kazakhstan legislation, available 24/7, free and open source.

## 6. Market & Competitor Analysis

**Competitors / alternatives:** general legal databases (e.g. adilet.zan.kz), generic chatbots (ChatGPT, etc.), traditional lectures/textbooks, international medical-law e-learning platforms.

**Positioning:** the only open-source, scenario-based trainer **localized to Kazakhstan's medical legislation**.

| | Strengths | Weaknesses |
|---|---|---|
| **Internal** | Local legal focus; open source; structured cases; AI feedback with citations | Small team; limited number of cases; dependence on LLM quality |
| | **Opportunities** | **Threats** |
| **External** | Growing e-learning demand; partnerships with medical universities; expansion to other countries/languages | LLM hallucinations; changes in legislation; large generic AI tools |

## 7. Features

- Email/password registration and login with **JWT**
- **Google Sign-In** (auto-creates account on first login)
- Profile management (basic + extended profile)
- **Case library** with categories and filtering
- Storage of user answers and attempt scores
- **AI evaluation** of open-ended answers via OpenRouter
- **AI Tutor** for legal consultations
- **Dashboard**: completed cases, average score, best result
- Token rotation (refresh tokens cycle on every use)
- CORS-ready for the Angular dev server

## 8. Tech Stack & Architecture

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.10+, Django, Django REST Framework |
| Auth | JWT (SimpleJWT), Google OAuth |
| AI | LLMs through OpenRouter API |
| Frontend | Angular |
| Data | Relational DB (SQLite for dev, PostgreSQL recommended for production) with parsed RK legislation |
| Testing | Postman collections |

```
MedlexAI/
├── backend/                 # Django REST API
├── frontend/                # Angular web client
├── MedLex_API_Documentation.pdf
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE
└── .github/
    └── dependabot.yml
```

## 9. How to Use

**Requirements:** Python 3.10+, pip, Node.js (for the frontend).

```bash
# 1. Clone the repository
git clone https://github.com/wwsqpor/MedlexAI.git
cd MedlexAI/backend

# 2. (Recommended) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment variables (see "Configuration")

# 5. Apply migrations
python manage.py makemigrations
python manage.py migrate

# 6. Parse and load legislation data
python management/commands/run_all_parse_commands.py
python management/commands/load_all.py

# 7. Start the development server
python manage.py runserver
```

API is available at `http://127.0.0.1:8000`.

**Frontend:**
```bash
cd ../frontend
npm install
npm start        # http://localhost:4200
```

**Typical user flow:** register → open Case Library → choose a case → answer the test + 2 open questions → receive AI feedback and score → track progress on the Dashboard → ask the AI Tutor.

## 10. API Overview

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/api/accounts/register/` | None | Create a new account |
| `POST` | `/api/token/` | None | Login — returns JWT pair |
| `POST` | `/api/token/refresh/` | None | Refresh access token |
| `POST` | `/api/accounts/auth/google/` | None | Google Sign-In |
| `GET/PATCH/PUT` | `/api/accounts/profile/` | Bearer | Current user profile |
| `GET/PATCH/PUT` | `/api/accounts/profile/extended` | Bearer | Extended profile |

Protected endpoints require `Authorization: Bearer <access_token>`.
Full request/response examples: [MedLex_API_Documentation.pdf](MedLex_API_Documentation.pdf).

## 11. Configuration

> ⚠️ **Never commit secrets.** Keep keys in environment variables / a local `.env` file (listed in `.gitignore`).

| Variable | Purpose |
|----------|---------|
| `SECRET_KEY` | Django secret key |
| `DEBUG` | `True` for development, `False` in production |
| `OPENROUTER_API_KEY` | Access to LLMs via OpenRouter |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Google OAuth credentials |

**CORS:** by default `http://localhost:4200` is allowed; add other origins in `CORS_ALLOWED_ORIGINS`.

**JWT lifetimes:** access token — 60 min; refresh token — 7 days (rotates on use).

**Production checklist:** strong `SECRET_KEY`, `DEBUG=False`, correct `ALLOWED_HOSTS`, PostgreSQL, SMTP, HTTPS, Gunicorn + Nginx.

## 12. Documentation

- [API documentation](MedLex_API_Documentation.pdf)
- [Contributing guide](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- Technical notes were also kept in Notion during development.

## 13. How to Contribute

We welcome contributions: new cases, legislation updates, bug fixes, translations, documentation.

1. **Fork** the repository and clone your fork.
2. Create a branch: `git checkout -b feature/short-description`.
3. Make changes and commit with clear messages (e.g. `feat: add dashboard endpoint`).
4. Push the branch and open a **Pull Request** to `main`, linking the related Issue.
5. Wait for review from at least one team member.

Details: see [CONTRIBUTING.md](CONTRIBUTING.md). Please follow the [Code of Conduct](CODE_OF_CONDUCT.md). Dependencies are monitored automatically by **Dependabot**.

## 14. License

Released under the **MIT License** — you may use, copy, modify, merge, publish, distribute and sell the software, provided the copyright notice and license text are included. The software is provided "as is", without warranty. See [LICENSE](LICENSE).

> MedLex AI is an **educational tool** and does **not** provide legal advice.

## 15. AI Usage Disclosure

| Tool | How it was used | Tasks |
|------|-----------------|-------|
| OpenRouter LLMs | Part of the product itself | Evaluation of student answers, AI Tutor |
| _Claude / ChatGPT_ | Development assistance | Drafting README structure, language editing, coding hints |

All analysis, design decisions and final code were reviewed and approved by the team.
