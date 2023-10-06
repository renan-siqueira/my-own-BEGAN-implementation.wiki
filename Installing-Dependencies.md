## Overview

Dependencies are external packages or libraries that your project relies upon. Properly managing these dependencies is crucial to ensure your project runs smoothly across different setups. This guide will walk you through installing the required dependencies for the project.

---

## Step-by-step Guide

### 1. Ensure Active Virtual Environment:

Before installing any packages, ensure you are inside your virtual environment. 

If not, follow the steps in the [Setting Up the Virtual Environment](https://github.com/renan-siqueira/my-own-BEGAN-implementation/wiki/Setting-Up-the-Virtual-Environment) guide.

### 2. Installing via requirements.txt:

The `requirements.txt` file lists all the necessary packages and their versions for the project. 

To install these, navigate to your project's root directory and execute:

```bash
pip install -r requirements.txt
```

### 3. Manual Installation:

If you don't have a GPU available, use the following command to install pytorch:

```bash
pip install torch torchvision torchaudio
```

### 4. GPU-Specific Packages:

If you have a GPU and want to harness its power for training, you might need GPU-specific packages. 

Install them using the provided instructions in the [Configuring the GPU](https://) section.

### 5. Checking Installed Packages:
To see the list of installed packages in your virtual environment, simply run:

```bash
pip freeze
```

---

## Tips and Troubleshooting

- **Version Conflicts:** Sometimes, a project might require specific versions of packages. Always check for any version specifications and ensure you install the right one.

- **Failed Installations:** Some packages might fail to install due to system-specific reasons. In such cases, searching the error message online often provides solutions.

- **Keep Dependencies Updated:** Over time, ensure you periodically update the dependencies to benefit from patches, security fixes, and new features. However, always test your project after updates to ensure compatibility.

---

## Additional Resources

- [Pip Official Documentation](https://pip.pypa.io/en/stable/)
- [Python Packaging User Guide](https://packaging.python.org/)