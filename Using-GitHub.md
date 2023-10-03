This is an overview stub for using GitHub. We'll fill this out more as time goes on and we collectively better understand how to use the various tools between git, GitHub, GitHub.dev, and GitHub codespaces.

# Introduction
`GitHub` is a collection of source code written by millions of people. There are tomes of information and documentation around GitHub and `git`. Starting out, we're going to focus mostly on the code and will give specific instructions in class on how to `commit` your code for the purposes of these assignments.

There is also a built-in environment to edit GitHub code. We're still figuring some of this out, so if you're reading this then congratulations on your trial by fire. Don't worry though, we're here in the Discord to make sure you can ask questions as needed.

# GitHub classroom
`GitHub classroom` is located [here](https://classroom.github.com/). You should see a class called "Team 1339 | Intro to Java 23-24". When you click on that, you will see a list of assignments that you have accepted. Using GitHub classroom lets me see everyone's assignments, who's submitted them, who's successfully completed them, etc.

## Accepting an assignment
When I'm ready to unlock an assignment, I will share a link to that specific assignment. There will be a button that says "Accept this assignment". After clicking on that, you should get a screen that looks like this:

~~placeholder~~

You will have to refresh the page a few times while it's creating your repo in the background. When it's good to go, your screen will look like:

![GitHub classroom showing that a student's repo is ready to go](https://raw.githubusercontent.com/Angelbots1339/IntroToJava/main/images/GitHub/assignment-ready-to-go.png)

You can click on the repo link now. It is the url that looks like https://github.com/Angelbots1339/i2j-assignment-01-jnesselr in the link above. Yours will have your username in it as well instead of `jnesselr`. You also won't have access to my repo and no one but myself and the other teachers for this classroom will be able to see any code you write.

## Looking at your repo
### Repo top menu bar
![The top menu bar of a GitHub repo showing Code, Issues, Pull Requests, Actions, Projects, Security, Insights, and Settings](https://raw.githubusercontent.com/Angelbots1339/IntroToJava/main/images/GitHub/repo-top-menu-bar.png)

This is the top menu bar for GitHub repos. Depending on your permissions or how the repo is setup, different things will show here. In your case, for example, you may not see the `Settings` tab.

I'll outline the ones in this image and how they're used:
* Code - This is your main view. It shows the code for the repo and shows your README.md file. You will interact with this tab often in this course.
* Issues - Often times with development, you will find a problem in your program where it doesn't work as expected. The issue may be too difficult or not important enough to fix immediately, so it needs to be written down. That's what the Issues tab is for. We will not use it until later in this class, if at all.
* Pull requests - A "Pull request" is how you contribute code back to a repository. See below for more info
* Actions - An "Action" is something that runs, usually automatically, when a change happens in the repo. When you change and commit code, there is an "Autograding" action that makes sure you did everything correctly.
# Projects - Projects are a way to organize things. Think of them as a Trello board. We won't be using those in this class.
# Security - GitHub likes making sure everything is secure with the application. If you posted some super secret key, GitHub may alert you about it here. We won't need to use this in this class.
* Insights - Feel free to check this out. This is a lot of info about your repo, how it's used, etc. It'll be pretty empty for you.
* Settings - You won't see this. This is how you control settings for your repo, give people access to it, etc. At the end of the class, I will transfer these repos to you and then you'll have access to this.