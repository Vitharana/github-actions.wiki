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

```
function test() {
  console.log("notice the blank line before this function?");
}
```