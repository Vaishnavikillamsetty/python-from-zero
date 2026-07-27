# 📦 Development Environment Setup

Welcome! 👋

Before writing your first Python program, you need to set up your development environment. This guide will walk you through installing everything you need.

## Prerequisites

- Windows 10 or Windows 11
- Internet connection
- Administrator access (recommended)

---

# 1️⃣ Install Python

Python is the programming language you'll use throughout this course.

## Step 1: Download Python

Visit the official Python website:

🔗 https://www.python.org/downloads/

Click **Download Python 3.x.x**.

---

## Step 2: Run the Installer

Open the downloaded installer.

**⚠️ Important**

Before clicking **Install Now**, make sure you check:

```
✅ Add Python to PATH
```

Then click:

```
Install Now
```

Wait until the installation is complete.

---

## Step 3: Verify the Installation

Open **Command Prompt** and run:

```bash
python --version
```

If that doesn't work, try:

```bash
py --version
```

Expected output:

```text
Python 3.x.x
```

---

## Step 4: Verify pip

Python installs **pip** automatically.

Run:

```bash
pip --version
```

Example:

```text
pip 25.x.x from ...
```

If you see a version number, pip is installed successfully.

---

# 2️⃣ Install Visual Studio Code (VS Code)

VS Code is a free and lightweight code editor used to write Python programs.

## Step 1: Download VS Code

Visit:

🔗 https://code.visualstudio.com/

Click **Download for Windows**.

---

## Step 2: Install VS Code

Run the installer.

You can keep all the default settings.

It is recommended to enable these options if available:

- ✅ Add "Open with Code" action
- ✅ Add to PATH
- ✅ Register Code as an editor

Click **Next** until the installation finishes.

---

## Step 3: Open VS Code

Launch VS Code.

You should see the Welcome screen.

---

# 3️⃣ Install VS Code Extensions

Extensions add extra features to VS Code.

## Step 1

Open VS Code.

Press:

```
Ctrl + Shift + X
```

This opens the **Extensions** panel.

---

## Step 2

Search and install the following extensions.

### Required

- Python (Microsoft)
- Pylance
- Python Debugger

### Recommended

- GitLens
- Error Lens
- Material Icon Theme

Wait until each extension is installed.

---

# 4️⃣ (Optional but Recommended) Install Git

> **Note**
>
> Git is **not required** to learn Python.
>
> You can complete this entire Python course without installing Git.
>
> However, Git is highly recommended because it helps you manage your projects, track changes, and upload your work to GitHub.

---

## What is Git?

Git is a **Version Control System (VCS)**.

It keeps track of changes in your project so you can:

- Save different versions of your code
- Undo mistakes
- Work on new features safely
- Collaborate with other developers

Git works **locally on your computer**.

---

## What is GitHub?

GitHub is a website where you can store Git repositories online.

Think of it like this:

| Git | GitHub |
|------|---------|
| Installed on your computer | Website |
| Tracks project changes | Stores projects online |
| Works offline | Requires internet |
| Version Control System | Cloud hosting platform |

Git and GitHub are different.

You can use Git without GitHub, but most developers use both together.

---

## Step 1: Download Git

Visit:

🔗 https://git-scm.com/downloads

Download the Windows version.

---

## Step 2: Install Git

Run the installer.

For beginners, simply keep all the default settings and click **Next** until the installation is complete.

---

## Step 3: Verify Git

Open Command Prompt and run:

```bash
git --version
```

Example:

```text
git version 2.xx.x.windows.x
```

---

## Step 4: Configure Git

Replace the values below with your own name and email.

```bash
git config --global user.name "Your Name"
```

```bash
git config --global user.email "your@email.com"
```

Verify your configuration:

```bash
git config --list
```

---

# 5️⃣ Verify Everything

Open VS Code.

Go to:

```
Terminal → New Terminal
```

Run the following commands.

### Check Python

```bash
python --version
```

---

### Check pip

```bash
pip --version
```

---

### Check Git (if installed)

```bash
git --version
```

If all commands display version numbers, your development environment is ready.

---

# ✅ Setup Checklist

## Python

- [ ] Python installed
- [ ] Python added to PATH
- [ ] Python version verified
- [ ] pip working

## VS Code

- [ ] VS Code installed
- [ ] Python extension installed
- [ ] Pylance installed
- [ ] Python Debugger installed

## Optional Extensions

- [ ] GitLens
- [ ] Error Lens
- [ ] Material Icon Theme

## Git (Optional)

- [ ] Git installed
- [ ] Git version verified
- [ ] Git configured

---

# 🎉 Congratulations!

Your development environment is now ready.

You can now start writing and running Python programs.