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