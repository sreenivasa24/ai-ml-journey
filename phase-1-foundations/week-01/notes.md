# Week 1 notes

## Day 1 (Thu 26 Nov 2026)

**What I did**
- Created a GitHub account and turned on 2FA
- Set up Git and an SSH key
- Created 2 repositories: `ai-ml-journey` and `sreenivasa24` (the special profile repo)
- In `ai-ml-journey`, created `phase-1-foundations/week-01/notes.md` to log my progress

**Git commands I learnt**
- `git status`: shows changes that aren't committed yet, and whether my branch is ahead of GitHub
- `git add .`: selects all changes in the current folder (`.` means the current folder)
- `git commit -m "message"`: saves a snapshot on my computer
- `git push`: uploads my commits to GitHub
- Order: add, commit, push

**What confused me**
- The git commands at first, and the output of `ssh-keygen`

**Day 2**

**My guess for venv**
instead of dedicated environment on my hardware device it creates a virtual environment which can be run in open source notebooks or collabs like jupyter and google collab

**what venv actually is**
it is for isolation and avoiding clashes. it enables python and pip installs to be done inside this venv folder only and not on system-wide homebrew folders. it helps avoiding clashing libraries from other projects

**python versioning problem initially**
.venv would be Python 3.13.9. That was wrong. Your list shows that 3.13.9 belongs to base under /opt/miniconda3, which is conda's environment, not Homebrew's Python. Homebrew's python3 is still 3.14.0. So the 3.13.9 you saw earlier probably came from a terminal with conda's base active, while your .venv was built from Homebrew's 3.14.0.

This doesn't cause a problem. NumPy, pandas, Matplotlib and JupyterLab all installed without errors on 3.14.0, which is the compatibility check I wanted. Nothing needs rebuilding. The update to a newer 3.14.x didn't take effect, but it's optional, so skip it for now.

**jupyter notebook**
created an ipynb notebook having some pandas code to check python working

**One habit for later**: if your terminal prompt shows (base) before (.venv), conda is also active. Run conda deactivate first, then source .venv/bin/activate, to keep the two apart.

to start or go into the environment through terminal the commands are
cd ~/code/ai-ml-journey
conda deactivate - to switch off conda's (base)
source .venv/bin/activate - switching the project env back on

My .venv and conda (base) are two separate things, and the VS Code kernel list showed many Pythons.

**Day 3**
**Branching**
created a practice branch
branches are used to create a alternative work environment or path to avoid changes in the main branch, we can merge them whenever we can when we want to. if the branch is not working or fails then we can just delete the branch without impacting the main branch

**git commands learned**
git switch -c practice-branch => -c is creating, switch to the created branch named "practice-branch"
git push -u origin practice-branch => -u is uploading to github, link them
git switch main => switching back to "main" branch
git branch -d practice-branch => -d is deleting in local the branch "practice-branch"

**kaggle**
learnt basic python things from the kaggle site upto booleans and conditionals

**day 5**
windows check
Local GPU: GTX 1050 Ti (Pascal, 4 GB) on a Windows 10 22H2 PC (Ryzen 3 2200G, 16 GB RAM), driver 560.94, CUDA 12.6 reported. Windows 11 not supported (CPU). ESU enrolled, runs to 12 Oct 2027. Needs PyTorch 2.14 with the CUDA 12.6 build, or a source build. Test at the start of Phase 3. Decide by Sep 2027 what happens when ESU ends.


