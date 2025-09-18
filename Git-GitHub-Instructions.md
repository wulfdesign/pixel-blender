### ** Detailed Git & GitHub Instructions**

Here is a step-by-step guide to get your project onto GitHub.

**Pre-requisites:** You need to have [Git](https://git-scm.com/downloads) installed on your computer.

#### **Step 1: Set Up Your Project Folder (On Your Computer)**

1.  **Create a Folder:** Create a new folder on your computer named `pixel-blender`.
2.  **Add Your Files:** Place all the files we've created inside this folder:
    *   `pixel-blender.html`
    *   `README.md`
    *   `prd.md`
    *   `gdd.md`
    *   `devlog.md`
    *   `.gitignore` (make sure it's named exactly this, with the dot at the beginning)

#### **Step 2: Initialize the Git Repository (On Your Computer)**

1.  **Open a Terminal:**
    *   On Windows, open Command Prompt or PowerShell.
    *   On macOS or Linux, open the Terminal app.
2.  **Navigate to Your Folder:** Use the `cd` (change directory) command to get into your project folder. For example: `cd C:\Users\YourName\Documents\pixel-blender` or `cd ~/Documents/pixel-blender`.
3.  **Initialize Git:** Run this command. It creates a hidden `.git` subfolder that will track all your changes.
    ```bash
    git init
    ```
4.  **Add All Files:** This command "stages" all the files in the folder, telling Git you want to track them. The `.` means "everything in the current directory."
    ```bash
    git add .
    ```
5.  **Make Your First Commit:** This command saves your staged files into the project's history. The `-m` flag lets you add a commit message. Your first one should be descriptive.
    ```bash
    git commit -m "Initial commit of Pixel Blender v1.5 with all features and documentation"
    ```
    Your code is now saved in your local Git repository!

#### **Step 3: Create the Repository on GitHub (In Your Browser)**

1.  **Go to GitHub:** Log in to your GitHub account.
2.  **Create a New Repository:** Click the `+` icon in the top-right corner and select "New repository."
3.  **Fill in the Details:**
    *   **Repository name:** `pixel-blender`
    *   **Description:** "A simple web tool for calculating multiplicative tint colors."
    *   **Public/Private:** Choose "Public."
    *   **IMPORTANT:** **DO NOT** initialize the repository with a `README`, `.gitignore`, or license. You already have these files, and checking these boxes can cause conflicts.
4.  **Click "Create repository."**

#### **Step 4: Connect and Push (Back on Your Computer)**

1.  **Get the URL:** After creating the repository, GitHub will show you a page with the title "…or push an existing repository from the command line." Copy the URL from that section. It will look like `https://github.com/YourUsername/pixel-blender.git`.
2.  **Add the Remote:** In your terminal (still inside the `pixel-blender` folder), run this command. Replace the URL with the one you copied. This command tells your local repository where its "origin" (its home on the internet) is.
    ```bash
    git remote add origin https://github.com/YourUsername/pixel-blender.git
    ```
3.  **Rename Your Branch (Best Practice):** The default branch name is often `master`. The new standard is `main`. This command renames it.
    ```bash
    git branch -M main
    ```
4.  **Push Your Code:** This is the final step. It uploads your commit from your computer to GitHub. The `-u` flag sets it up so that in the future, you can just type `git push`.
    ```bash
    git push -u origin main
    ```

You're done! Refresh your GitHub repository page, and all of your files will be there.
