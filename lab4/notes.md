1. global was probably used for assigning the account name and email to the full git account and not only the locally on this repository only

2. .  ..  .git  .venv appeared on ls -a, in .git - (.  ..  HEAD  config  description  hooks  info  objects  refs)

3. arka17@DESKTOP-4GD6Q7A:~/Desktop/CodingCafe$ git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
        .venv/
        .vscode/
        Variables.py
        __pycache__/
        lab4/
        random.py
        week02/

nothing added to commit but untracked files present (use "git add" to track)


4. On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore
        .vscode/
        Variables.py
        lab4/
        random.py
        week02/

nothing added to commit but untracked files present (use "git add" to track)

5. It should be committed, not ignored as it will tell the git which are the files needed to be ignored.

6. README.md moved from the working directory to the staging area because git add README.md staged it for the next commit.

7. Git printed “14 files changed, 2266 insertions(+)”, so it said 14 files were changed.

8.  The first seven characters are c7e6b21, which are the shortened commit ID used to uniquely identify that commit.

9. the steps were - edit , stage, commit and check the status.

10. Not sure but probably because the user wants this to be highlighted and read by the person looking through the repository.

11. gh auth login helped logging in using the one time use code instead of the password.

12. The front page is showing README.md, because GitHub automatically displays a repository’s README.md as its main introduction page.

13. No, pushing did not change my local history; the same three commits are still there in the same order.

14. A private repository exists on GitHub but only people with acces, repository that doesn’t exist on GitHub can’t be accessed or viewed by anyone there.