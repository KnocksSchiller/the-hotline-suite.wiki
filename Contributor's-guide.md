This is the more thorough rundown on how to become a contributor of this project, mainly for those who either don't know much about coding at all, or those who want to contribute on the site's technical aspects.

A simple setup for people familiar with GitHub and coding can be found on [this page's readme file](https://github.com/KnocksSchiller/the-hotline-suite?tab=readme-ov-file#for-contributers-or-those-interested).

If you can't fully commit to the project, we have an [alternative for non-coders](https://github.com/KnocksSchiller/the-hotline-suite/wiki/Contributor's-guide#I-cant-code-to-save-my-life-surely-there-must-be-a-way-to-help), if the setup is too much for you.

# I'm new to coding, where do I start?
If you're completely new to coding, I advise you to install the following tools for a smooth working environment:
- git
- Node.js
- Visual Studio Code

The last one is my personal recommendation, but can be replaced with any IDE / text editors. There are plenty of guides and tutorials on the web on how to properly install each one of those tools. They should be pretty straightforward and do a much better job than me.

Once you installed git to your system, make sure to configure it with
```
git config --global user.name "your name"
```

and

```
git config --global user.email “you@example.com”
```

**on your terminal** (or cdm, powershell, cygwin, etc.). If your system's terminal acts up, consider installing a better one like Git Bash ~~or Git GUI for the desperate~~.

**Note:** You don't paste code snippets with `Ctrl + V`, but by clicking the `right mouse button` in the terminal instead.

**To become a collaborator**, you have to make a GitHub account and send a message to the page's maintainer. Later, we'll invite you to the team, which will be sent by GitHub to your registered email address. You can already begin setting up the project during the wait and contribute, but you can only upload your work, once you're in the team.

## Setting up the project

As mentioned in the readme, first you clone this project into your local environment. To do that, navigate to an empty folder (the more disk space it has, the better) and open your terminal in that direction OR navigate to said destination with the terminal using the `cd` command.

Here's one example on how to do that in Windows 10 and Git Bash installed. There might be a different option available like `Open in Terminal` or Powershell, depending on the operating system you're using.

![navigation to terminal on windows 10. Here with Git Bash](https://i.imgur.com/Wx3E327.gif)

Once you're there you clone the project into the folder by typing:

```
git clone -b dev https://github.com/KnocksSchiller/the-hotline-suite.git
```

You can try it out with the SSH variant too, I just prefer this one as I run into less issues with it.

Once you cloned it, your folder should be filled with the project's files and sub-folders. Now open this folder in Visual Studio Code and create a terminal inside of it, there's a column named `Terminal` at the top of the application. To keep our environments as clean as possible, we want to create a branch of our own, to not interfere with other people's contributions. To do that, you go to your newly made terminal and type

```
git checkout -b "dev-myBranch"
```
Consider replacing `myBranch` with your name, or at least something that's unique. You can check other branches with `git branch -a` if you're curious.

At last, you have to install the libraries that are necessary to run this project at all. Simply type
```
npm install
```

into the terminal. Now you're pretty much set for contributing to this project. To see if it works correctly, type

```
npm run serve
```
This creates a **local build** of the website, which you can check with the links the terminal provides. You can view it both on desktop and on phone, as long as they're connected to the same network (e.g. your Wi-Fi). You can stop the local build by pressing `Ctrl + C` in the terminal.

# The site's structure

As mentioned in the readme, the website uses the Vue.js framework, it means all the cool stuff of this site can be easily added, modified and adjusted by separating certain components into different files, all with their own unique styles, properties and behaviors. The Vue CLI provides simple commands to create local builds both compressed and running. 

Those do not affect the site's status, as they're merely the version on your PC, not the one uploaded to the hosting server. Apart from the changes you did on your local build, the main difference between the local build and the remote one is that the download action in the `Lost & Found` section actually works, as the links are properly set within the hosting server's environment.

## What's there to contribute?

While the foundation and management structure of the website have been solidified, the content of the site itself is relatively barebones. Simply put, the site needs plenty more text, pictures, graphics and entries both in `Lost & Found` and in `HLM-Likes`.

You can find a more thorough rundown in our [ToDo list](https://github.com/KnocksSchiller/the-hotline-suite/wiki/ToDo-list)

# So, I made some contributions, now what?

First, I suggest to test out the changes with

```
npm run serve
```

and check for any inconsistencies on the website. Make sure to close the command after you're done by pressin `Ctrl + C`, otherwise you won't be able to make any further changes.

Once you're done checking, you can upload your changes to the cloud by typing

```
git add .
```
which puts all your changes to the **staging area**. You can check the status of your build with `git status` too. Next, we confirm those changes with 

```
git commit -m "my message"
```

The message can be anything you want, but the rule of thumb is to **always describe them as clearly as possible** (though still brief), since it's our first reference to the commit itself. Once you made the commit, you can upload it with

```
git push origin myBranch
```
If it's your first time on this branch type in `git push --set-upstream origin myBranch`.

Once the push was successful you can create a pull request. Here's a quick rundown on how it'll look like:

![pull request preview with pending approval](https://i.imgur.com/5pOKqYo.gif)

As you can see the pull request needs at least one person to approve of your changes, before it can be merged into the parent branch. Make sure the structure at the top is always `dev <- yourBranch`. You can add a request at the top right corner and add one of the collaborators (ideally the maintainer). We will look into your changes and leave a comment, if there's an issue with your request, otherwise it should be pretty straightforward. Once it's approved either you or the maintainer can merge the changes into the `dev` branch. **Just make sure the request says** `rebase and merge` for the sake of convenience.

Once it's merged, the changes will be applied to the dev branch, which triggers a pipeline, that uploads the changes to AWS. You can check the status of the dev environment at dev.the-hotline-suite.com, then perhaps at the-hotline-suite.com.

## Please note!

When working on a team, it is important to be up to date with the newest version of the project. Since you're most likely working on your own branch, type in

```
git pull --rebase origin dev
```
so that your branch is in the know of the parent branch's new features. I always recommend doing that **before** you start making your own changes and before pushing your new features, should your work take longer.

As always, feel free to ask for assistance by the maintainer(s) should you run into any problems.

# I can't code to save my life, surely there must be a way to help!
If the whole setup of the project and the workflow with git is too much for you, feel free to contact us and make your suggestions. From there, we'll see if we can implement your idea(s) and will credit you accordingly for that. 

Still, I recommend to become an active developer, since all the hard work has been done already, and all we need to do is fill out the placeholders.
