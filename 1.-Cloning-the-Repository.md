## Introduction

Cloning a GitHub repository creates a local copy of a remote repo. This allows you to save all versions of files and the entire commit history on your local machine, enabling you to work on the project, make changes, and even contribute back.

---

## Step-by-step Guide

### 1. Ensure you have Git Installed:

Before you can clone a repository, make sure you have Git installed on your machine. If you haven't installed it yet, visit the [official Git download page](https://git-scm.com/downloads) and follow the instructions for your operating system.

### 2. Open Terminal or Command Prompt:

Navigate to the location on your computer where you want the local repository to be saved.

### 3. Clone the Repository:

Enter the following command:

```bash
git clone https://github.com/renan-siqueira/my-own-BEGAN-implementation.git
```

This command creates a new directory in your current location, initializes a `.git` directory inside it, fetches all the repository data, and checks out the latest version.

### 4. Navigate to the Project:

Once cloning is completed, navigate to the project directory using:

```bash
cd my-own-BEGAN-implementation
```

Now, you're inside your local copy and ready to explore or make changes!

---

## Troubleshooting Common Issues

- **Permission Denied (publickey):** This error occurs when Git doesn't have the necessary permissions to connect to the repository. It's often due to not having SSH keys set up. You can either set up SSH keys or use the HTTPS URL (as shown above) to clone the repo.

- **Repository Not Found:** Ensure you have the correct URL of the repository. Also, make sure you have access to private repositories if the repo isn't public.

---

## Additional Resources

- [Git Documentation](https://git-scm.com/doc) - The official Git documentation is a comprehensive resource for all Git-related queries.
