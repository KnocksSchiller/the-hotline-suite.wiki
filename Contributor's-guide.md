This is the more thorough rundown on how to become a contributor of this project, mainly for those who either don't know much about coding at all, or those who want to contribute on the site's technical aspects.

A simple setup for people familiar with GitHub and coding can be found on [this page's readme file](https://github.com/KnocksSchiller/the-hotline-suite?tab=readme-ov-file#for-contributers-or-those-interested).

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

At the moment the website needs some serious work on its content, mainly with text but also with graphics. Here's a short list on things you can do:

### Text:
- Getting Started page, chapter 1, 2, 3, 4, 5
- HLM1-Modding page
- Places To Talk
- Lost And Found, section "how do I play lost entries"

Most texts are located in `texts.json`, which is in `src/assets/data/`. Simply put, it's a huge list of snippets, where you can add as much text and pictures as you want. The name of each snippet should be self-explanatory. Usually the texts structured like this:
- title
- first text
- image
- extra text

The image and extra text are a list, so you can add as many paragraphs and images as you want. If you want to add a paragraph without an image in-between, simply add a `""` instead of an image, which will leave a gap. You can add images into the `public/screenshots/` folder. Make sure they're in the correct subfolder for better organization.

Sites like `HLM1-Modding` and `Places To Talk` can be found in `src/views/` and can be modified as you see fit. The `.vue` files can be easily modified with HTML syntax. If you don't know how to write that, I suggest you to look up some guides or tutorials online. Try to keep the structure simple and ideally keep the structure similar to the already made sites.

### Graphics:
- tab icon (favicon.ico at public folder, 32x32)
- main page's logo (either in fancy colors or even as a GIF, if you're daring)
- header's logo (ideally something simpler)
- fitting icons for main page categories (300 x 300px)

You can add images into the `public/screenshots/` folder. Make sure they're in the correct subfolder for better organization. To wire them correctly into their respected elements, either look at the image URLs of the .json files at `src/assets/data/`, or at `src/views/Homeview.vue` for the main page's logo.

Since the site revolves around Hotline Miami, I recommend drawing them in pixel art first. If that doesn't work, regular digital art could work too. Feel free to send me a message for any questions or suggestions. 

### Lost & Found

You're always welcome to add lost entries at the "Lost & Found" section, be it for public access or in the wanted list. If you possess a lost entry, send the .zip file to the maintainer, ideally with as much information as possible. Screenshots are also welcome, ideally in a 16:9 aspect ratio.

Each individual entry can be added in `lfEntries.json` at `src/assets/data/`. The wanted list can be modified at `texts.json`, same directory.

### HLM-Likes

If you think there's a HLM-like game that could be added here, feel free to modify the `hlmLikes.json` file in `src/assets/data/`. Make sure the information is correct and always add the platforms the game can be played on (e.g. Steam, PS4, Xbox One).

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

As you can see the pull request needs at least one person to approve of your changes, before it can be merged into the parent branch. Make sure the structure at the top is always `dev <- yourBranch`. If the team sees any issues, we will comment on your request until it's resolved.

After that, the changes will be applied to the dev branch, which triggers a pipeline, that uploads the changes to the hosting server. You can check the status of the dev environment at dev.the-hotline-suite.com, then perhaps at the-hotline-suite.com.

## Please note!

When working on a team, it is important to be up to date with the newest version of the project. Since you're most likely working on your own branch, type in

```
git pull --rebase origin dev
```
so that your branch is in the know of the parent branch's new features. I always recommend doing that **before** you start making your own changes and before pushing your new features, should your work take longer. Feel free to contact the maintainer should you run into any issues.

As always, feel free to ask for assistance by the maintainer(s) should you run into any problems.