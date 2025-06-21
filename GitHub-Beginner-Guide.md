## **What is GitHub?**

GitHub is an online platform that allows people to store, manage, and collaborate on projects, especially coding or documentation projects, using a system called Git. Now you might be wondering what Git is. Git is a version control system. That means it tracks changes to files over time, so you can go back to previous versions if you make a mistake, see who changed what and when, and collaborate with others without overwriting each other’s work. Git is open source and free to everyone. GitHub takes the power of Git and puts it in the cloud so that you can access your work from anywhere, it makes it visual and easier to use, adds collaboration tools like issues, pull requests, and more. Think of GitHub as Google Docs for code and technical projects, with way more control and collaboration tools.

***

## **Important GitHub Features and What They Mean**

*   **Repository:** A storage space for your project, containing all files and their revision history.

* **Branch:** A separate line of development. The default branch is usually called main. You can create branches to develop features or fix bugs independently.

* **Fork:** A copy of someone else's repository that is made under your own GitHub account.

* **Issue:** A way to track tasks, enhancements, or bugs related to your project.

* **README:** A markdown file that provides an overview of your project, how to set it up, and how to contribute.


***


## **How to Get Started with GitHub**
Here’s a basic checklist for getting set up:

**1. Create a GitHub Account**

> * Go to https://github.com/ and sign up. Pick a username that represents you professionally (your name works just fine).

**2. Set Up Your Profile**

> * Add a profile photo and short bio. This helps people know who you are when you contribute to public repositories.

**3. Install GitHub Desktop**

> * Download GitHub Desktop here: https://desktop.github.com/. This tool helps you use GitHub visually, instead of through the command line.

**4. Join or Fork a Repository**

> * If you're contributing to the COAST Lab GitHub, you’ll fork this repository so it will create your own copy to work on.

**5. Clone the Repository**

> * Use GitHub Desktop to “clone” (download) the repository to your computer. This gives you a local folder where you can edit files.


### **Additional Helpful Features to Get Started**

* **Clone the Repository:** Use GitHub Desktop to clone the COAST Lab repository to your local machine.

* **Commit:** A snapshot of changes made to the files in a repository. Each commit has a unique ID and message describing the change.

* **Commit Changes:** In GitHub Desktop, review your changes, write a descriptive commit message, and commit them to your branch.

* **Make Changes:** Edit files using VS Code or another editor. Save your changes.

* **Push Changes:** Push your commits to GitHub to update the remote repository.

* **Pull Request:** A request to merge changes from one branch into another. Pull requests facilitate code review and discussion before integration.

* **Create a Pull Request:** On GitHub, open a pull request to propose merging your changes into the main branch.

* **Create a Branch:** In GitHub Desktop, create a new branch for your work to keep changes organized.

* **Review and Merge:** After review, merge your pull request to integrate your changes.


***


## **Practice**


***


## **Common Mistakes and Tips**

1. **Making Edits Directly on the Main Branch**
     > * **Mistake:** Beginners often make changes directly to the `main` branch because sometimes they don't realize you are supposed to make a branch, and also because GitHub places you on the `main` branch automatically when you first create a repository.

     > * **Tip:** Create a new branch for each feature or fix. This keeps your `main` branch stable and lets you test or review changes before merging.

2. **Merging Pull Requests Without Reviewing**
     > * **Mistake:** Users sometimes merge pull requests without reviewing what was changed or checking for errors.

     > * **Tip:** Always review the "Files changed" tab and read any comments or suggestions. This helps avoid bugs and promotes good collaboration practices.

3. **Not Adding a README File**
     > * **Mistake:** Many repositories don’t include a README, which can confuse other users (or your future self).

     > * **Tip:** Add a README.md file to explain what the project does, how to use it, and who maintains it. This is the first thing visitors see when they open your repository.

4. **Deleting a Repository Without Backing It Up**
     > * **Mistake:** Deleting a repository without having another copy means all your files and history are lost.

     > * **Tip:** Before deleting a repository, either download it as a ZIP file or make sure you have a local clone saved.

***


## **Organization Tips**

1. **Use Clear Repository Structure**
> * Organize your files into folders with descriptive names (e.g., Photos, Data Analysis, Firmware, etc.).

2. **Always Include a README File**
> * Your `README.md` should include:
>      * Description of the project
>      * Explanation on how to install/use/run it
>      * List any dependencies or requirements
>      * Include contact info or contribution guidelines
> * Use Markdown for clean formatting

3. **Create and Name Branches Clearly**
> * Use branches for new features, fixes, or experiments
> * Name them descriptively
>      * `fix/typo-in-README.md`
> * Delete branches after merging if they’re no longer needed


