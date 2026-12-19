git add file.md stages a change, meaning "put this in my next snapshot."
git commit -m "message" saves everything you've staged as one commit.
git status shows what you've changed and what's staged. Run it all the time.
git diff shows the exact lines you've changed but haven't staged yet. git diff --staged shows the staged ones.
git log --oneline lists your commits