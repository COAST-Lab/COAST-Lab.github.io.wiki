## **What is GitHub Desktop?**

GitHub Desktop is a user-friendly application that allows you to interact with GitHub repositories without using the command line. It simplifies tasks such as cloning repositories, creating branches, committing changes, pushing and pulling updates, and resolving merge conflicts. By providing a visual interface, GitHub Desktop makes it easier for beginners to manage version control and collaborate effectively. 


***


## **How to Get Started**

1. **How to Install**
   > * Go to https://github.com/apps/desktop 
   > * Download and install the application
   > * Sign in with your GitHub account
   > * Choose a local folder where your repositories will live

2. **Clone a Repository**
   > * Click `File > Clone Repository`
   > * Select the repository you would like to clone
   > * Choose a local folder on your computer to store
   > * Select "Clone" - now you have a local copy that can be stored on your computer to work with

3. **Make Local Changes**
   > * Open your local repo folder in your code editor (like VS Code)
   > * Edit or add files as needed
   > * Save changes like you normally would

4. **Commit Changes**
   > * Go back to GitHub Desktop
   > * You’ll see a list of changed files in the "Changes" tab
   > * Add a summary message describing what you changed
   > * Click "Commit to main" (or the branch you're on)

   *  **Tip:** You can uncheck files you don’t want to include in the commit.

5. **Push Your Changes to GitHub**
   > * After committing, click “Push origin” (top bar)
   > * This sends your local changes to GitHub.com, updating the remote repository

***

## **How GitHub Desktop Connects With Everything**

GitHub Desktop acts as a bridge between your local computer and your online GitHub account. It keeps your project files in sync between GitHub.com, your computer’s file system (File Explorer), and your code editor (VS Code for example). When you clone a repository using GitHub Desktop, it downloads a local copy of that project to your computer. Any changes you make to files—whether through VS Code or directly in File Explorer—will be automatically detected by GitHub Desktop. From there, you can commit changes, write summaries, and push them to your GitHub repository online. It also helps you pull updates from GitHub.com to keep your local version current. This makes GitHub Desktop a powerful visual tool for managing version control without needing to use the command line.


***

## **Common Mistakes and Tips**

1. **Forgetting to Pull Before Making Changes**
     > * **Why it's a problem:** You might miss important updates from GitHub.com and cause merge conflicts.

     > * **Tip**: Always click **"Fetch origin"** and then **"Pull origin"** before you start working.

2. **Committing Without a Clear Message**
     > * **Why it's a problem:** It's hard to understand what each commit does when reviewing project history.

     > * **Tip:** Use short, descriptive messages like "Added a graph for data" rather than "Fixed something".

3. **Editing the Wrong Branch**
     > * **Why it's a problem:** You might accidentally change the `main` branch instead of working on a feature branch.

     > * **Tip:** Use the “Current Branch” menu to double-check which branch you’re on before you start editing.

4. **Trying to Commit Without Saving Changes**
     > * **Why it's a problem:** GitHub Desktop only sees saved changes—unsaved work in VS Code won’t show up.

     > * **Tip:** Make sure you save your files in VS Code (or your editor) before committing in GitHub Desktop.

5. **Committing Too Many Files at Once**
     > * **Why it's a problem:** It’s hard to tell what each change was for, and you risk breaking multiple things at once.

     > * **Tip:** Commit related changes in small, manageable chunks.

6. **Ignoring Merge Conflicts**
     > * **Why it's a problem:** Skipping or rushing through conflicts can cause broken code or lost work.

     > * **Tip:** Take time to read and resolve conflicts carefully. GitHub Desktop will highlight the files that need fixing.

7. **Not checking What You're Committing**
     > * **Why it's a problem:** You might accidentally include personal notes, test files, or wrong versions.

     > * **Tip:** Review the list of changed files before hitting “Commit” and uncheck anything you don’t want to include.

8. **Assuming GitHub Desktop Automatically Saves to GitHub.com**
     > * **Why it's a problem:** Changes are only pushed to GitHub.com when you click **Push origin**.

     > * **Tip:** Always push your commits when you’re done, especially before switching computers or asking for feedback.


***

## **Practice**