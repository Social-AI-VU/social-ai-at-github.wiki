# How we organize ourselves

### Project Conventions:
* We will utilize one main Roadmap project, plus separate projects for major features (such as Cloud/Multi-user, GOAL/MARBEL agent, etc.)
  * Not every feature needs its own project, but we should create new feature projects to focus on sub-issues that are more relevant to specific teams rather than for everyone as a whole.
* Each feature project should have a designated team.
* Issues on the board should be being actively worked on with someone assigned to them.

### Branching/Issue Conventions
* Add issues by going to the associated project and clicking ‘add-item’. Make sure to include the associated repo, relevant tags, and person assigned to it.
* New branches will be created for each issue. Keep them local until they are ready to be published for review and merged.
* Sub-issues should be added to the associated project directly, not to the Roadmap project, unless relevant.
* Thesis students who are working with SIC on their separate projects should fork the repo.

### Meeting Conventions
* Meeting notes can be stored in the ‘status updates’ of each project. So when the Cloud/Multiuser team has a meeting, create a new status update with the notes of the meeting. Organizational decisions should be moved over to this Wiki.

***

# How to Use SIC

## Overview

The SIC framework is now split into two repos, essentially a backend and frontend

The first, [social-interaction-cloud](https://github.com/Social-AI-VU/social-interaction-cloud), is where the core of the framework is located. It serves as a Python package that is hosted on [PyPi](https://pypi.org/project/social-interaction-cloud/). The hosted package is updated once a new tag is pushed and it is manually approved (currently, Karen is the one who does this).

The second, [sic-applications](https://github.com/Social-AI-VU/sic_applications), holds all the demo files and examples for how to use the SIC package. It also includes a ‘conf’ folder where the Redis configuration is, as well as folders to place Dialogflow and OpenAI keys.

## Usage

### Install
If you're someone who just wants to use SIC and not change the framework, you install the package by running:
`pip install social-interaction-cloud`

### Running Services
Now, there are shortcuts to run services that are built-in the python package. So to start the face-detection service, you run: `run-face-detection`.

Some services have dependencies that are not natively installed with the SIC package, since they are not necessary unless the service is being used. To install extra dependencies associated with a service, run `pip install social-interaction-cloud[SERVICE_NAME]`

Some services, like DNN face detection/recognition, require additional files (such as model files) that are not hosted in the repo. You must download the files and pass their paths in as arguments when you run the service. It is currently up to you where to place these.

All of the shortcuts, dependency install commands, and additional files for services are outlined here [here](https://socialrobotics.atlassian.net/wiki/spaces/CBSR/pages/2178973697/Available+services).

### Altogether

1. Make sure SIC is installed in the current environment
2. Start redis: `redis-server conf/redis/redis.conf`
3. Start service (if applicable)
4. Run SIC application

***

# How to Create a Dev Environment

## Overview 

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