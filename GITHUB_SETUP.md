# How to Push Your Code to GitHub

Since Git is not installed on your system, you need to set it up first. Here are two ways to do it.

## Option 1: The Easiest Way (GitHub Desktop)
Depending on your preference, this might be simpler as it provides a visual interface.

1.  **Download & Install:** [GitHub Desktop](https://desktop.github.com/)
2.  **Sign In:** Open the app and sign in with your GitHub account.
3.  **Add Your Project:**
    *   Go to **File** > **Add Local Repository...**
    *   Click **Choose...** and navigate to your project folder:
        `c:\Users\Akshat Rathod\OneDrive\Desktop\Dfy landing page`
    *   Click **Add Repository**.
4.  **Publish:**
    *   Click the **Publish repository** button in the top toolbar.
    *   Make sure the name is `dfy-landing-page`.
    *   Uncheck "Keep this code private" if you want it to be public.
    *   Click **Publish Repository**.

---

## Option 2: Using the Command Line (Git Bash / Terminal)

1.  **Download & Install:** [Git for Windows](https://git-scm.com/download/win)
    *   Run the installer and use the default settings.
2.  **Restart Terminal:** Close any open terminals (PowerShell, Command Prompt, VS Code) and reopen them to recognize the `git` command.
3.  **Run these commands:**
    Copy and paste these commands into your terminal inside your project folder:

    ```bash
    # Implement git in the current folder
    git init

    # Add all files to staging
    git add .

    # Commit the changes
    git commit -m "Initial launch of Dfy Landing Page"

    # Rename the branch to main
    git branch -M main

    # Link to your GitHub repository
    git remote add origin https://github.com/AkshatRathod7/dfy-landing-page.git

    # Push the code
    git push -u origin main
    ```
