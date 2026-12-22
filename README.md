# Student chatbot

Graduation project: a chatbot on the school's website that answers students' questions from official school documents and shows its sources.

Draft plan (not yet approved): https://claude.ai/artifact/PM8yqHGwbgbho4ukzmUqZy

This layout follows the draft plan. No application code has been written here yet, and the technology choices below can still change.

| Folder | What goes in it |
| --- | --- |
| `backend/` | Server: document processing, search, answers, API (proposed: Python, FastAPI) |
| `frontend/widget/` | Chat window for the school's website (proposed: React, TypeScript) |
| `frontend/admin/` | Admin page for documents and the question log |
| `data/raw/` | Original school documents, unchanged |
| `data/processed/` | Cleaned text made from `data/raw/` |
| `data/documents.csv` | List of every document, with its office, dates and link |
| `evaluation/questions.csv` | Test questions with reference answers |
| `evaluation/results/` | Results of each experiment |
| `docs/report/` | Written report |
| `docs/slides/` | Defense slides |

## Rules

- Use only public documents, or documents the owner has agreed to in writing.
- Remove names, student IDs, phone numbers and emails from test questions.
- Keep API keys in a file named `.env`, which Git ignores. Never put them in the code or the widget.
