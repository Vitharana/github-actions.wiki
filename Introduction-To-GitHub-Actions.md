Welcome to the github-actions wiki!

# GitHub Actions 
GitHub Actions is a platform to automate developer workflows

I found The following youtube video very useful:
[Video](https://www.youtube.com/watch?v=R8_veQiYBjI)

## What are workflows?
Github : platform for open source projects
* It has a lot of developers 
* The codes are publicly available

Github allows users to make issues so that the contributors could fix them,
once they are done they will make a pull request

![Github Work Flow](https://github.com/Vitharana/github-actions/blob/main/Images/Github%20work%20flow.png)

This is an example of a typical workflow and what happens when a change to the code had occurred
 
Next after such correction there would be a requirement to build the apps and redeploy the working applications

Following diagram shows the action that happens when the code is updated to fix a bug
 ![](https://github.com/Vitharana/github-actions/blob/main/Images/Picture2.svg)

## What is GitHub Actions
This  a tool available in github platform to automate the workflow as much as possible until the point that is close to the deployment when some
**change** occurs in the github repository, these **changes** are called called **github events** 

**Some github events are:**
* Issues
* Pull requests
* New contributors joining the project
* Merging pull requests to the master branch

## How will github actions automate these workflows?
1. Listen to events
2. Trigger some predefined workflow

Example of such a task that the programmers have to take care is shown as follows

[[https://github.com/Vitharana/github-actions/blob/main/Images/Picture4.svg|width=200px]]

## CI /CD With Github Actions

The most common work flow for a repository can be simply expressed as follows

[[https://github.com/Vitharana/github-actions/blob/main/Images/Picture6.svg|width=300px]]

CI/CD  in github actions provides an environment to connect different tools & deploy the apps without the requirement for the user to install libraries and plugins

## Steps
1. Push the locaal code to a github repository
2. In the actions tab available in github click it and use a template that matches your requirement

Once you select a template you can from there onwards automate the workflow

[[https://github.com/Vitharana/github-actions/blob/main/Images/Picture5.png|width=800px]]

once you select a template a workflow can be created based on your need, you can use predefined actions that are already available to accomplish 
different tasks. These predefined actions are github repositories which can be seen at the following link:

[Github actions](https://github.com/actions)

Inside an actions repository you can find a file with the name "action.yml" where the logic will defined

## Workflow file format
When you open the template you will see some of the things that I include as follows
```
name:
on:
jobs:
```
**name**
This is optional to de defined, it used as an identifier for the workflow

**on**
This is required to be defined, here the events to trigger actions are defined

**jobs**
This is required to be defined, these are the **steps** that should be executed according to the defined events

**steps**
This contains an attribute called **uses:** which includes the action to be performed we can use the predefined actions available in github repositories

```
uses:actions\checkout@v2
```

You may have noticed that the above has '@v2' it denotes the version of the respective action that we are using

## Example workflow file 

```
# This workflow will install Python dependencies, run tests and lint with a single version of Python
# For more information see: https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-python

name: Python application

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

permissions:
  contents: read

jobs:
  build:

    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3
    - name: Set up Python 3.10
      uses: actions/setup-python@v3
      with:
        python-version: "3.10"
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install flake8 pytest
        if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
    - name: Lint with flake8
      run: |
        # stop the build if there are Python syntax errors or undefined names
        flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
        # exit-zero treats all errors as warnings. The GitHub editor is 127 chars wide
        flake8 . --count --exit-zero --max-complexity=10 --max-line-length=127 --statistics
    - name: Test with pytest
      run: |
        pytest
```

In the above sample code we can see selection like :
```
steps:
-uses:
```
This is an attribute to use an action

To run some commands like linux commands, the following attribute with **run:** is used
```
run:
```

The following workflow file is to be triggered when some change happens to the repository for example when a pull request is made,
when the workflow is executed its details can be vied within the github console to know more details.

## Where does all this happen ?
The execution of the logic happens on github servers, each job will run in a fresh virtual environment.
The jobs are executed in parallel, but in some situation we may want to wait until some jobs are executed specially when we want some thing to get published.in such situations the workflow file could be set with the following attributes:

```
publish:
 needs:build
```

under the jobs: attribute we can specify the platform that we run the code,
```
jobs:
  build:

    runs-on: ubuntu-latest
```
There are even attributes to run on multiply operating systems as well which involves attributes like,
```
strategy:
matrix:
os:
```

## The use of secret variables
some services on the internet we might require the login details, as we cannot include them open to the public these variables have to be stored as secrets not visible to the public this can be done by going to the settings -> secrets 
here we can create secret variables such as user names and passwords

These variables can be used within our workflow file by using the following format:
```
username:${{secrets.my_user_name}}
password:${{secrets.my_passwords}}
```

I have included my hand written note it has some extra details as well using java, docker:
[Hand written note](https://github.com/Vitharana/github-actions/blob/main/Note_GitHub_Actions.pdf)