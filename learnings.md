# My Git Learnings

## Day 2
- Learned the edit → stage → commit → push loop
- Understood what staging means
- Practiced git status, git add, git commit, git push

## Day 5
- Learned why .gitignore is critical for security
- Created .gitignore with patterns for secrets, logs, OS files
- Verified git refuses to stage ignored files
- Understood pattern syntax: *.log, logs/, .env*

## Day 6
- Used git log with flags: --oneline, --graph, --author, --since
- Inspected specific commits with git show
- Compared commits using git diff HEAD~1 HEAD
- Used git blame to find who wrote every line
- Filtered log by file and by commit message
- Practiced the detective workflow for finding bugs in history

##Day 7
git reset --soft HEAD~1    # removes commit, keeps changes STAGED
git reset --mixed HEAD~1   # removes commit, keeps changes UNSTAGED (default)
git reset --hard HEAD~1    # removes commit AND deletes the changes forever 

## Day 7
- git restore <file> — undo unstaged changes
- git restore --staged <file> — unstage a file
- git reset --soft HEAD~1 — remove last commit, keep changes
- git reset --hard HEAD~1 — remove commit AND changes (dangerous!)
- git revert HEAD — safe undo for pushed commits
- Rule: never reset pushed commits on shared branches
- Rule: always revert what's already on GitHub

## Day 8
- Understood origin — the nickname for the remote GitHub repo
- git fetch downloads changes without touching local files
- git pull = fetch + merge in one step
- git branch -r shows remote branches
- git branch -a shows all local and remote branches
- git branch -vv shows tracking relationships
- git fetch --prune cleans up deleted remote branches
- Real morning routine: fetch → log → pull → start work

## Day 9
- Deliberately created merge conflicts to practice resolving them
- <<<<<<< HEAD = current branch version
- ======= = divider between versions
- >>>>>>> branch = incoming branch version
- Resolution steps: edit file → remove markers → git add → git commit
- git merge --abort = safely cancel a conflict mid-way
- Prevention: pull daily, short-lived branches, communicate with team

## Day 10
- Forked a real open source repo on GitHub
- Learned the two-remote setup: origin (my fork) + upstream (original)
- Made a real contribution to first-contributions repo
- Opened a PR from my fork to the original repo
- Synced fork with upstream: git fetch upstream → git merge upstream/main
- Rule: always push to origin, never to upstream directly