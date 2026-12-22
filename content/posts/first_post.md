+++
date = '2026-11-30T14:10:04-05:00'
draft = false
title = 'Hugo Guide and Sophomore Start'
featuredImage = "/img/Week-One/Hugo.png"
featuredImagePreview = "/img/Week-One/Hugo.png"
+++
Welcome to my first post!

<!--more-->

## Who am I?

My name is Brandon Dong! So far this is my first post.
 This week we have been introduced to the light box project. This will most likely take up most of december to finish. 
 My plan during this lightbox project is to make a lightbox that is simple but does some *neat* tricks.

I have started work on this website, its made with Hugo.
Thoughout this week, I spent my time making a website and making a guide for Hugo.
I had lots of help from the upperclassmen as they are the few people who know how to use Hugo.
Located underneath this paragraph is a guide made to help you use hugo.





## Getting Started with Hugo (Windows)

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




## Getting Started with Hugo (Mac/Linux)

**THIS IS A GUIDE FOR MAC AND LINUX, IF YOU ARE LOOKING FOR WHATS AFTER INSTALLING GO TO THEMES WITH HUGO**

To get started, Open up the terminal on your OS of choice,

(TO BE FINISHED)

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
 Now, you've got your theme, time to actually make a post.

 First, open your terminal and type this command:
 ```text
hugo new content content/posts/WeekOne.md
```
This command will make a new .md file located inside the posts folder.

Now, open up the WeekOne.md file, if done correctly it should look like this:

![PostFile](/img/Week-One/PostMDFile.png)

**VERY IMPORTANT, PLEASE MAKE SURE THAT "draft = false" IN ORDER FOR YOUR POST TO SHOW UP**











## Markdown Language with HTML 

Your posts uses a language called Markdown.

Markdown is a fairly simple langauge to use.

Here's a cheat sheet:
[Markdown Cheat Sheet](https://www.markdownguide.org/cheat-sheet/)

If wanted, HTML code also works in these blog post files, This can be very helpful to people who have large images that may take up too much of their post.

An example line of HTMl allows for an image to be resized by pixels.

```text
<img src="/img/foldername/Example.png" alt="Example" width="x" height="y">
```









## Writing in your first post

Posts are serious, keep any tomfoolery out of your posts as this website will be used as your history of being inside the MVTHS Engineering and Robotics shop. In order to see if your post is up to standards, use the [Weekly Blog Rubric](https://docs.google.com/spreadsheets/u/1/d/e/2PACX-1vTB6FtVFF_ur72z9hOrGcYqnYliwvzPD_YvaukFXGfNQAgcsM_INk_ONTtEK3PopCuJkcqlAkwiyxdT/pubhtml).

Now, return to your .md file you made and start typing away, 
markdown is compatible with plaintext allowing you to type to your heart's content 

(or until you meet the 10 points on your blog post rubric ).

Here's an example post:

![PostFile](/img/Week-One/ExampleCode.png)
![PostFile](/img/Week-One/ExampleTextWeb.png)

## Photos in posts

As shown in the rubric, **to get full score, you must include at least five images**. To insert images, you must create a new folder in the static folder called img. After, to keep it neat, make a folder for your blog post, personally I like to number my weeks. **IMPORTANT! DO NOT ADD SPACES IN YOUR FOLDER NAME, IT WILL NOT WORK.** Your filetree should match somewhat like this.
```text
SiteName/
├─ static/
│  ├─ img/
│  │  ├─ Week-Number/
│  │  │  ├─ Code.png
```
Now, after putting your image into the folder. You can reference the photo by either using HTML or markdown.
Examples are under, please note that the top is Markdown and the bottom is HTML.
```text
![Example](/img/Week-Number/ExampleCode.png)
<img src="/img/Week-Number/Example.png" alt="Example" width="x" height="y">
```
 The alt text for markdown is the box [].




## Bringing your site online (Vercel)

You have a website, but its stuck in your computer and not outside into the web. [Vercel](https://vercel.com/) is a free hosting site that can allow you to bring your site into the world wide web.

First, make a new github repository. 

Then paste this command replacing "siteurl" with your github repository link.

```text
echo "# ExampleSite" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin siteurl
git push -u origin main
```

Then after or if you are updating the site, paste this:
```text
git add .
git commit -m "updated"
git push origin main
```

Then, make a vercel account. I'd recommend to use your personal account as your medford.k12.ma.us account is limited and will get deleted after your senior year.
Make your team name anything you want, then link your github by clicking the button. Choose your repository and import it. Now click deploy. 

If done correctly, your website should be working and have it's own URL.

![PostFile](/img/Week-One/VercelExample.png)

If you would like to change the URL, Go to the domains tab and click the 3 dots then edit.

CONGRATS!!! You made a Hugo website. Here is the link to the example site made with this guide:
[Example Site](https://mvths-hugo-examplesite.vercel.app/)

## Editing your site from home

There are two ways of doing this, either pulling your repository (Highly Recommended) or editing straight off of GitHub.

# Pulling your REPO



# Using GitHub
It's as simple as finding your post file and editing it using the GitHub editor.
**DO NOT FORGET TO PULL FROM YOUR REPO AFTER USING THIS OR ELSE YOUR WEBSITE WILL BE DE-SYNCED.**
