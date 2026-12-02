# Contributing to Medlex AI

Thank you for your interest in Medlex AI, an educational platform that helps
medical students practice legally sound decisions under the legislation of the
Republic of Kazakhstan. Contributions of all kinds are welcome.

## Ways to contribute

- Report bugs or inconsistencies in API responses
- Suggest new features or improvements
- Improve documentation
- Add or review medical-legal cases and references to RK legislation
- Submit code via pull requests

## Getting started

1. Clone the repository (team members) or fork it first (external contributors):
   ```bash
   git clone https://github.com/wwsqpor/MedlexAI.git
   cd MedlexAI
   ```
2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Copy `.env.example` to `.env` and fill in the values
   (e.g. `SECRET_KEY`, database settings, `OPENROUTER_API_KEY`).
   **Never commit secrets.**
4. Apply migrations and run the server:
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```

## Workflow

1. Create a branch from `main`:
   `feature/<short-name>`, `fix/<short-name>` or `docs/<short-name>`
2. Make focused changes; keep one logical change per pull request.
3. Run the tests before pushing:
   ```bash
   python manage.py test
   ```
4. Commit with clear messages (e.g. `feat: add average score endpoint`,
   `fix: handle empty answer in evaluation`).
5. Push your branch and open a Pull Request describing:
   - what was changed and why,
   - how it was tested (include Postman examples for API changes).

## Code style

- Follow PEP 8 and Django / DRF conventions
- Use serializers for validation; keep business logic out of views where possible
- Add or update tests for new behavior
- Keep API response structures consistent and document changes for the frontend team

## Reporting issues

Open a GitHub Issue at https://github.com/wwsqpor/MedlexAI/issues with a clear title, steps to reproduce, expected vs. actual
behavior, and relevant logs or request/response samples (without secrets or
personal data).

## Important note

Medlex AI is an educational tool and does not constitute legal advice.
Legal content added to the project should cite the relevant RK legal norms.

## Code of Conduct

By participating, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).
