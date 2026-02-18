# Table of Contents
1. [How to Create a Dev Environment](#how-to-create-a-dev-environment)
2. [Development Workflow for Adding Features in SIC](#development-workflow-for-adding-features-in-sic)
3. [How to Test Development Code on Robots](#how-to-test-development-code-on-robots)
4. [Dev Checks](#dev-checks)
5. [How to Work on Sphinx Documentation](#how-to-work-on-sphinx-documentation)

# How to Create a Dev Environment

Rather than installing the SIC framework from PyPi, you will clone the Git repo and install it onto a virtual environment in editable mode. This is so that you can develop within the applications repo while also making changes to the framework and see them immediately reflected in your application.

## Process Outline

1. Create a virtual environment
2. Clone repos
3. Install framework in editable mode

## Step-by-Step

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

# Development Workflow for Adding Features in SIC

Tutorial on the development process of adding new features to SIC.

## Preliminaries

- Create a dev environment (see [here](https://github.com/Social-AI-VU/social-ai-at-github/wiki/How-to-Create-a-Dev-Environment))
- Activated venv within dev environment

## Step-by-Step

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

# How to Test Development Code on Robots

By default the robots use the most recent formal version of SIC (i.e. whatever is on the main branch of the social-interaction-cloud). However, say you make some changes to the framework code and you want to test it on a robot before pushing to the main branch. You can easily do this by passing in 'dev_test' and 'test_repo' arguments when you initialize your robot of choice within your application.

With Pepper, for example:

`Pepper(ip, dev_test=True, test_repo="/path/to/your/dev_repo/social-interaction-cloud")`

'dev_test' indicates that you want to bypass using the default version of SIC and use a test version. If this argument is not passed in as true, the robot will automatically make sure it uses the most recent, formal version of SIC. 'test_repo' is the path to where you've stored the social-interaction-cloud Git repository, where you're editing the framework code. In this directory you should be checked out to the branch you want to test on the robot. This directory is zipped up and installed on the robot.

Once you've installed your test version of SIC onto the robot you do not need to keep passing in the 'test_repo' argument unless you make more changes to the framework. In fact, you will want to get rid of the argument, because installing a test version of SIC onto the robot eats up a few minutes every time you run the application. However, you still need to keep the 'dev_test' flag so the robot runs whatever the latest test code was.

I usually have two lines of code per robot in my applications that I will toggle by commenting out as I'm developing:

`Pepper(ip, dev_test=True, test_repo="/path/to/your/dev_repo/social-interaction-cloud")`

`# Pepper(ip, dev_test=True)`

If I make changes to the framework I make sure I uncomment the first line and comment the second so that the new framework code is installed. Once I do that, if I am only making changes to the application, I uncomment the second line and recomment the first.

# Dev Checks

Here are a list of things that devs should check before merging changes into the repository:

1. No f-strings
* Python 2 is incompatible with f-strings, which is used by the Naoqi robots. To ensure compatibility, all f-strings should be replaced using the format() method instead.
2. No Unix utilities
* Windows machines do not support Unix utilities like grep, awk, etc. so these should be avoided in any code.
3. Make sure you edit `setup.py` of `social-interaction-cloud` if necessary to add entry points for services, extra packages, etc.

# How to Work on Sphinx Documentation

1. Git clone the social-interaction-cloud repo
     - make sure you checkout a new branch from main.
2. Run `pip install -e .` within the social-interaction-cloud folder to install SIC in local, editable mode.
3. Run `pip install -e .[docs]`, which will install the dependencies necessary to compile the documentation.
4. `cd docs` and run `make html` (`./make html` if on Windows) to compile.
5. You may get some warnings but as long as it says `build succeeded`, you should be good.
6. Open the index.html file inside social-interaction-cloud/docs/build/html/ in your browser to preview.
7. Make your changes to .rst files under docs/source/
8. After previewing, push your changes to your branch and create a pull request.

- You will have to repeat steps 4-6 every time you make changes to the docs (you can just refresh your browser after compiling).
- If you install and use any new packages (keep them to a minimal), make sure you add them under the 'docs' requirements in the setup.py file.
- See other .rst files inside docs/source/ for reference on how to write new doc files.