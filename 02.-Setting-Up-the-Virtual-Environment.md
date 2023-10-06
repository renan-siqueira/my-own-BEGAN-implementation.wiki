## Why Use a Virtual Environment?

A virtual environment is an isolated environment in which you can install software packages without affecting your system's global Python setup. It's especially useful in managing dependencies and ensuring consistency across different projects. 

Using a virtual environment ensures that the project runs smoothly with the specified versions of libraries, irrespective of updates or changes in global installations.

---

## Step-by-step Guide

### 1. Ensure Python is Installed:

Your system should have Python installed. If it's not, download and install the latest version of Python from the [official website](https://www.python.org/downloads/).

### 2. Open Terminal or Command Prompt:

Navigate to your project's directory where you've cloned the repository.

### 3. Create a Virtual Environment:

Use the following command to create a new virtual environment named `.venv` (or another name of your choice):

```bash
python -m venv .venv
```

This command creates a folder in your project directory which will contain the Python executable and any dependencies you install while the environment is activated.

### 4. Activate the Virtual Environment:

#### For Linux/Mac:

```bash
source .venv/bin/activate
```

#### For Windows:

```bash
.venv\Scripts\activate
```

Upon activation, your terminal or command prompt should show the name of the virtual environment, indicating that it's currently active.

### 5. Deactivate When Done:

When you're done working in the virtual environment, you can deactivate it and return to your global Python setup with the following command:

```bash
deactivate
```

---

## Best Practices

1. **`Always use a virtual environment for your projects`** to prevent version conflicts between packages.
1. **`Don't commit your virtual environment to version control.`** It can be large, and others can recreate it from your requirements.txt.
1. **`Regularly update your dependencies`** but test your project each time to ensure compatibility.

---

## Additional Resources

[Official venv module documentation](https://docs.python.org/3/library/venv.html)
