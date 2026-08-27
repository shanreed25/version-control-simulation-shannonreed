# SBA Version Control Reflections


### Steps you took to create and manage branches

1. Initialized git using `git init`
2. Added `html`, `css`, and `.md` files and staged using `git add .` and `git commit -m 'added base html'`
3. Created `review/main` branch using `git checkout -b review/main`
4. Created `feature/header` branch using `git checkout -b feature/header`
5. Created `feature/footer` branch using `git checkout -b feature/footer`
6. Checkout to the `feature/header` branch and added the header then staged using `git add .` and committed using `git commit -m '....`
7. Checkout to the `feature/footer` branch and added the footer then staged using `git add .` and committed using `git commit -m '....`
8. Checkout to the `review/main` branch and merged the `feature/header` branch, with no merge conflicts
9. From the `review/main` branch, the `feature/footer` merge had merge conflicts and I resolved it by editing the file.
10. Staged and committed the changes for the `review/main` branch
11. Create a New GitHub Repository and linked local repository to GitHub using `git remote add origin https://github.com/shanreed25/version-control-simulation-shannonreed.git`
12. Staged Commited and Pushed chnages to Github




### How you handled the merge conflict.

> From the `review/main` branch, the `feature/footer` merge had merge conflicts and I resolved it by editing the file.
The header and the footer overlapped, and it looked like some of the code was not there so i just went into the file and kept what I wanted and resolved it that way.


### How the pull request process helped you ensure code quality and collaboration.

> Pull request helps ensure code quality and collaboration by giving you a structured way to review code before integrating the code into the main codebase. It allows you to check the quality of the code and also collaborate with other developers