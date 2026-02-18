# Overview
1. How to Create a Dev Environment
2. Development Workflow for Adding SIC Features

## How to Create a Dev Environment

Rather than installing the SIC framework from PyPi, you will clone the Git repo and install it onto a virtual environment in editable mode. This is so that you can develop within the applications repo while also making changes to the framework and see them immediately reflected in your application.

### Process Outline

1. Create a virtual environment
2. Clone repos
3. Install framework in editable mode

### Step-by-Step

1. Create a new folder to hold dev environment, set it as active working directory
```
mkdir sic_dev
cd sic_dev
```
2. Create a new virtual environment and activate
```
python -m venv .sic_dev_venv
source .sic_dev_venv/bin/activate
```
3. Clone both repos
```
git clone https://github.com/Social-AI-VU/social-interaction-cloud.git
git clone https://github.com/Social-AI-VU/sic_applications.git
```
4. Go into framework directory and install in editable mode
```
cd social-interaction-cloud
pip install -e .
```
5. To verify, run `pip list` and you should see something like this:
<p align="center">
  <img src="https://github.com/user-attachments/assets/a4fb58b1-bad6-438a-931f-c383f1c3c456" width="600">
</p>

## Development Workflow for Adding Features in SIC

Tutorial on the development process of adding new features to SIC.

### Preliminaries

- Create a dev environment (see [here](https://github.com/Social-AI-VU/social-ai-at-github/wiki/How-to-Create-a-Dev-Environment))
- Activated venv within dev environment

### Step-by-Step

1. Create a new feature branch from the main branch of the `social-interaction-cloud` repo within your dev environment.
2. If your change will consist of new demos/capabilities for applications (as opposed to a simple bug fix), meaning you will be editing the `sic_applications` repo, also create a feature branch with the same name from the main branch of the `sic_applications` repo.
3. Make changes to the `social-interaction-cloud` within your dev environment.
4. Test your changes by running applications with `sic_applications`. Create new demo files within `sic_applications` if necessary.
> [!NOTE]
> It is up to you to determine what demo applications are appropriate to run to test your changes. If you are changing something fundamental (such as the behavior of the ComponentManager or SICApplication), you should test at least one demo for each type of device. If you're only adding a new service and a demo, you should only need to test the new demo unless your code changes touch other SIC elements.
5. Repeat steps 3-4 until everything is working as expected.
6. Before you create pull requests, make sure you pull and merge with the main branches of each repo in case any changes were made to the main branches as you were developing
7. Go through [Dev Checks](https://github.com/Social-AI-VU/social-ai-at-github/wiki/Dev-Checks) and make sure you aren't making any common mistakes
8. Create pull requests for each branch.
9. Wait for review, address comments as needed.