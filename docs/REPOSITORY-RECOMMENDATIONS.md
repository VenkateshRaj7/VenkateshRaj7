# Repository checklist

I could not open your repositories while preparing this (GitHub fetch was rate-limited), so these are checks for you to run on each repo, not findings. Send me the repo files or paste the README and folder tree and I will write each project README for real.

## Do this first: secrets
Public repos get scraped for API keys within minutes.
```bash
git log -p --all -S "AIza" | head       # Gemini / Google keys start with AIza
git log -p --all -S "API_KEY" | head
git ls-files | grep -E "\.env|\.db$|\.sqlite"
```
- If any key ever appeared in a commit, **rotate it**, even if you deleted it later. Git history keeps it.
- Keep keys in `.env`, load them with `python-dotenv`, and commit a `.env.example` with fake values.
- Do not commit `*.db` files that contain real user data.

## Per-repo checklist
| Check | Emotion-Recognition | Farmer-Assistant | AI-Interview-mirror | Python-Training |
|---|---|---|---|---|
| About text and topics set | | | | |
| README: what, why, screenshot | | | | |
| `requirements.txt` with pinned versions | | | | |
| Run instructions tested on a clean venv | | | | n/a |
| `.gitignore` (venv, `__pycache__`, `.env`, `*.db`) | | | | |
| LICENSE chosen | | | | |
| No hardcoded keys | | | | |
| Folder structure explained in README | | | | |

AI-Interview-mirror note: its camera features need separate virtual environments because of a protobuf conflict between MediaPipe, TensorFlow/DeepFace and google-genai. Say this in the README so visitors do not hit it blindly. Also remove unused empty folders (`models/`, `routes/`) or fill them.

## License
MIT is the common choice for portfolio projects. GitHub > Add file > Create new file > type `LICENSE` > pick a template. Your call, since it decides how others can reuse your code.

## Per-project README skeleton
```markdown
# Project name
One sentence: what it does and for whom.

![demo](docs/demo.gif)

## Features
## Tech stack
## Getting started
1. git clone ...
2. python -m venv venv && venv\Scripts\activate
3. pip install -r requirements.txt
4. copy .env.example .env   (then add your own key)
5. python app.py
## Project structure
## Roadmap
## Contributing
## License
```

## Community files
Ready-to-copy versions are in `docs/templates/`: `CONTRIBUTING.md`, `SECURITY.md`, and a bug report issue template. For `CODE_OF_CONDUCT.md`, use GitHub's built-in generator (Insights > Community Standards) so you get the standard Contributor Covenant text. Add these to AI-Interview-mirror first. It is the one other people are most likely to try.

## Five viewers, quick test
- Recruiter: can they see stack and one result within 10 seconds? Needs a screenshot in each project README.
- Professor: needs a short "what I learned / method" paragraph per project.
- Developer: needs install steps that work from a fresh clone.
- Contributor: needs CONTRIBUTING.md and a few `good first issue` labels.
- General visitor: needs the one-sentence plain-language summary at the top.
