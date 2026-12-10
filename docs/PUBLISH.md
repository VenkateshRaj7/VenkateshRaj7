# Publish steps

The profile README only shows on your profile if the repository is named exactly like your username and is **public**: `VenkateshRaj7/VenkateshRaj7`.

## 1. Create the repo (once)
GitHub > New repository > name `VenkateshRaj7` > Public > tick "Add a README" (you will overwrite it).

## 2. Push the files
```bash
git clone https://github.com/VenkateshRaj7/VenkateshRaj7.git
cd VenkateshRaj7

# copy README.md and the assets/ folder from this package into this folder
# (docs/ is optional; keep it out of the profile repo if you want it clean)

git add README.md assets/
git commit -m "Redesign profile README with animated banner and project showcase"
git push origin main
```
If your default branch is `master`, use `git push origin master`.

## 3. Check
- Open https://github.com/VenkateshRaj7 and hard refresh (Ctrl+F5).
- Open the README on a phone, or in the GitHub mobile app.
- If an image looks broken, open its URL directly. Relative paths are case-sensitive: `assets/hero-banner.svg` is not `Assets/Hero-Banner.svg`.

## 4. Profile settings worth changing
- Profile > Settings > "Include private contributions on my profile". Work done in private or local repos then counts on your graph.
- Add a one-line bio: `B.Tech IT student | AI, computer vision and Python | Open to internships`.
- Pin the same 4 repos, in this order: Emotion-Recognition, Farmer-Assistant, AI-Interview-mirror, Python-Training.
