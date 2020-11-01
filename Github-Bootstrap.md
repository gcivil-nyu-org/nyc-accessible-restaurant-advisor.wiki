# How to set up a local environment
Note: Virtual environment name must end with ```venv```
```
python3 -m venv my-venv
source my-venv/bin/activate
./scripts/setup.sh
```

# What to do if your port 8000 is being used
Find PID using this command:
```
sudo lsof -i tcp:8000
```
Kill server using this command:
```
kill -9 PID
```

# How to maintain repo branch
The workflow is: branch-name -> develop -> main

The develop and main branch must only be edited through pull request instead of the git push command

# How to make a pull request
1. Make a new branch or Switch to existing branch

   If the branch you want to work on has already exists, you can simply switch to that branch: (do this before actually editting codes!!!)
   ```
   git checkout <branch-name>
   ```

   Otherwise, make a new branch for the feature to work on and switch to that branch:
   ```
   git checkout -b <branch-name>
   ```

   If you only want to create a branch but remain on the current branch:
   ```
   git branch <branch-name>
   ```

   And then update your branch with the develop branch before coding:
   ```
   // you should do this under the branch you want to work on
   git pull origin develop
   ```

2. After completing your work, run the code locally and test features before you make a new commit.

3. Make a new commit.
   ```
   // Add all changed files into new commit
   git add .

   // Create a new commit
   git commit -m "commit message"

   // Check all changed files
   git status
   ```

4. After committing our code locally, we should merge develop branch into local branch first

   **This is to ensure that your local branch is up-to-date. In case some files are changed when you're working on your code.**

   ```
   // Merge the latest team develop branch
   git pull origin develop
   ```

5. Push the branch to the remote repo
   ```
   git push origin <branch-name>
   ```

6. Open the github website, and create a new pull request, which merges into develop from your working branch. 
   
   Remember to choose reviewers and write short descriptions.

   A reviewer is responsible for code review in order to find any mistakes in the code.
   
   Add related issues if there are.
   
   Click `Merge Pull Request` if there is no issues.