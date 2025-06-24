## **What is Visual Studio Code?**

Visual Studio Code (VS Code) is a free, lightweight code editor developed by Microsoft. It’s popular for writing code, editing text-based files, and integrating with Git and GitHub. It supports many languages (Python, HTML, JavaScript, etc.), is highly customizable, and works well with version control.


***

## **How to Get Started**

1. **How to Install**
   > * Go to the official VS Code website: https://code.visualstudio.com/
   > * Click "Download for Windows", macOS, or Linux, depending on your system.
   > * Run the Installer
   > * Once installed, open VS Code.

2. **Install the Particle Workbench Extension**
   > * Go here to download the Particle Workbench: https://www.particle.io/workbench/
   > * Create an account using your email address of choice (select 'Education' for account type if applicable). Also, make sure you have Visual Studio installed prior to running the installer.
   > * Log into Particle on Visual Studio if it doesn’t automatically (this is important because you won’t be able to install necessary libraries without being logged in).

3. **Opening a File**
   > * First, it is important to know that you shouldn't just open a single file. Open the entire folder where your project lives so VS Code can manage all the files, Git tracking, and settings.
   > * Click File > Open Folder (Windows) or File > Open (Mac).
   > * Navigate to the folder that contains your code/project.
   > * Click Select Folder or Open.


***

## **Helpful Features**

* **Explorer (left panel):** Shows your opened folder's files.

* **Editor (center):** Where you write or view code.

* **Tabs:** Each open file appears in a tab.

* **Terminal (bottom):** Lets you run commands directly (optional).

* **Extensions (sidebar):** Install language support, linters, etc.

* **Compile:** Checkmark button in the top right corner. This checks for errors and turns it into code that the device can run.

* **Flash:** Lightning bolt beside the compile button. This sends that code to your device’s brain so it can start doing the task.

* **How to Open the Particle Command Palette:** Ctrl+Shift+P (Windows); or Command+Shift+P (Mac); or select the 'view' tab > Command Palette; or click the 'Launch Command Palette' button on the 'welcome' tab.

* **How to Save:** press Ctrl+S (Windows); or Cmd+S (Mac)


***

## **How VS Code and GitHub Desktop Work Together**

Visual Studio Code (VS Code) and GitHub Desktop work together to help you manage, edit, and track your code projects more efficiently. VS Code is your workspace — where you open files, write code, and make edits. GitHub Desktop is your version control tool. It keeps track of every change you make and helps you organize, save (commit), and upload (push) your changes to GitHub.com, where your project is stored online. This setup is especially helpful for beginners because it separates writing code (in VS Code) from managing versions and collaboration (in GitHub Desktop), while keeping everything connected and organized.


***

## **Practice**

To get comfortable with using VS Code and Particle Workbench, a great place to start is by following the "Getting Started with Cell-Enabled Water Level Sensing" guide. It walks you through the basics while giving you hands-on experience with the electronics.

Follow along here to get started:

https://github.com/COAST-Lab/Open-Water-Level/blob/main/Firmware/Getting_Started%20with%20Cell-Enabled%20Water%20Level%20Sensing.md 

***

## **Common Mistakes and Tips**

1. **Opening a Single File Instead of a Folder**
     > * **Mistake:** Opening just one file (like index.html) instead of the entire project folder. This is a problem because VS Code won’t show you related files, Git changes, or project structure.

     > * **Tip:** Always go to File > Open Folder and select the whole project directory.

2. **Forgetting to Save Files Before Running Code**
     > * **Mistake:** Editing code and then running it without saving, resulting in outdated or missing results.

     > * **Tip:** Use Ctrl+S (or Cmd+S on Mac) often, or turn on Auto Save via File > Auto Save.

3. **Editing Particle Code Without Logging In First**
     > * **Mistake:** Making changes to your code or trying to compile/flash without being logged into your Particle account. This is a problem because Particle Workbench uses your account to connect to your devices, access cloud tools (like cloud compilation), and flash firmware. If you're not logged in, actions like `particle flash` or `particle compile` may fail silently or show confusing errors.

     > * **Tip:** Before editing or uploading Particle code, if the sign-in tab does not pop open when you start up VS Code, you can select the Particle Workbench tab by selecting the icon (should be the 6th icon down on the left sidebar). After that, you will be able to click the Login, then select Login with username, and press Enter. 

