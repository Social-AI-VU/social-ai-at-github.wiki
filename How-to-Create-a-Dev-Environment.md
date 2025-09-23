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