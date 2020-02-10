# Prerequisits
1. Git (https://git-scm.com/downloads)
3. Unity Hub (https://unity3d.com/de/get-unity/download)
4. Unity Version 2019.3.0f6 

# Cloning the Repo
1. Navigate to a place where you want your project folder to be
2. Right click and select "git bash here"
3. Type following inside the Git Bash (You can paste via "Shift + Einf")
```
git clone https://github.com/LB31/OnceUponMongolia.git
```
4. Now you should have your local version of the repository

# Opening the Project in Unity
1. Open Unity Hub
2. If not already done, install Unity Version 2019.3.0f6
3. Switch to the "Projects"-Tab and select "Add"
4. Select the repository folder and Unity Hub will add the project to the list
5. Click on the project to open it

# Git Workflow (Git Bash inside the repository folder)
1. Make sure to have your local repo clean 
    1. ```git status``` shows all locally modified files
    2. If there are no modifications, you're good to go
2. Get the newest version (```git pull```)
3. Create a new branch for your feature (```git checkout -b feature/<featureName>```)
4. Start working on the feature
5. Work on something to advance towards the goals of the feature
6. Whenever you have accomplished something individually complete, commit your changes (```git commit -m "<message>"```)
    1. Please provide a git-message that will help to understand what you have done
7. Repeat steps 6 and 7 until you completed the feature
8. Apply the changes made to master since checkout (```git rebase origin/master```)
    1. If there are conflicts, message someone who really knows what to do ;)
9. Push your feature to the repo (```git push --set-upstream origin feature/<featureName>```) 
10. Apply your feature to master
    1. Go to your repository on Github
    2. Click on **New pull request**
    3. Select **master** as base and **feature/\<featureName\>** as compare 
    4. Add at least on person as **Reviewer**
    5. Create the Pull Request
    6. Now wait till at least person has reviewed and accepted your pull request and confirm it
    7. Delete your branch **feature/\<featureName\>**
11. You're ready to start a new feature

# Universal Tipps for Unity
- It's best to work on a personal Unity Scene to create Prefabs and other Assets
- Always open Unity after adding Assets to the project outside the Editor (This allows Unity to import them correctly)
- Always make sure that there is a meta file for each newly added asset