+++
date = '2026-11-30T14:10:04-05:00'
draft = false
title = 'First Post!!! (Including a guide for Hugo!)'
+++
Hello is this thing on?

# Who am I?

My name is Brandon Dong!

So far this is my first post.
 
I have strated work on this website, its made with Hugo.
Hugo is a website making software that uses markdown. I was able to set up Hugo by going through the guides and getting help from the upperclassmen.






## Getting Started with Hugo

Here's the link to get started with Hugo! [Hugo Download](https://gohugo.io/getting-started/quick-start/)

When you get onto the website download both **[GIT (windows)](https://git-scm.com/download/win) and HUGO (Shown later)**

Next, open a command prompt.

On Windows: **Win-R** then type **cmd** 

![Windows Run Window](/img/Week-One/Run_Window.png)

Then, use this command to start your new site
```text
hugo new site SiteNameHere
```
If done correctly then your command prompt should look like this:

![Photo of command prompt after running the above command](/img/Week-One/CommandPrompt.png)

Congrats! You've made the basic starting point to your website.

To actually open your folder paste these commands, swapping out SiteNameHere to your chosen site name
```text
cd SiteNameHere
code .
```

You should see a program called Visual Studio Code open. If done correctly, this is how your screen should look like.

![VsCode](/img/Week-One/VsCode.png)

Afterwards, open the terminal of your VSCode by clicking the Terminal button above or using the shortcut **Ctrl + `**
## Themes with Hugo!
There are many themes to choose from! Here's a screenshot.
 ![test](/img/Week-One/HugoThemes.png)

For this example, I'll be using the theme [Hugo Coder](https://github.com/luizdepra/hugo-coder).

To install a theme, find the instructions on the download page of the theme, for Hugo Coder, the commands are as followed:
```text
git init
git submodule add https://github.com/luizdepra/hugo-coder.git themes/hugo-coder
```
There's a great [example TOML file](https://github.com/luizdepra/hugo-coder/blob/master/exampleSite/hugo.toml) located on that website.

If you followed the steps to downloading this theme, use this command to get the website URL:
```text
hugo server
```
If done correctly, you should see this as your result (please note that the avatar is not working due to the static file not existing.):
![Example](/img/Week-One/WebsiteExample.png)
 ## Creating your first post!