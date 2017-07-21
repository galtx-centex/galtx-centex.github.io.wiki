Before we start.

You should have [Git](https://git-scm.com/) installed on your machine, and the website's code [on your machine](https://github.com/gpa-centex/gpa-centex.github.io/wiki/How-to-Get-the-Code)

I'd also recommend installing an advanced text editor, like [Atom](https://atom.io/), [VS Code](https://code.visualstudio.com/), or [Spacemacs](http://spacemacs.org/), for editing files.
For the purposes of this wiki, I'm assuming you are using Atom. 

# The 3 Files

Every Greyhound on the website has 3 files. 

1. The Greyhound's picture file
2. The Greyhound's thumbnail file
3. The Greyhound's bio file

## The Picture File

The Greyhound's picture file is a normal image file that is simply a cute picture of the Greyhound.  This file is displayed prominently on the Greyhound's bio page.

It's size and shape do not matter (although keeping the image's max length at or under 1,024 pixels is preferable).

All Greyhound picture files go in the `img`.

## The Thumbnail File

The Greyhound's thumbnail file is a copy of the picture file, but at a square ratio and exactly 300x300 pixels in size.
This file is displayed in any list of Greyhounds, e.g. the Available Greyhounds [page](http://gpa-centex.org/greyhounds/).

You can most likely use the photo editing software that came with your computer to crop and size the thumbnail image.

All Greyhound thumbnail files go in the `thm` folder, which is located in the `img` folder.

## The Bio File

The Greyhound's bio file is a special text file that lists the Greyhound's attributes (e.g. color, sex, etc) and a blurb about the Greyhound.

All Greyhound bio files go in the `_greyhounds` folder, and are all named for their Greyhound and are all suffixed with the file extension `.md`, e.g. Sleepy's bio file is `sleepy.md`

# Adding a Greyhound

Here we will list the steps you should take to add a Greyhound to the website.

Since I'm assuming you are using Atom, each action is going to be accompanied with a link to the Atom [documentation](http://flight-manual.atom.io/) for that action.

## 1. Get the latest website code

Start by opening the website folder in Atom [*][1]

Switch to the "source" branch [*][2]

And "Pull" the latest code for the website! [*][3]

[1]: http://flight-manual.atom.io/getting-started/sections/atom-basics/#opening-directories "Opening Folders in Atom"
[2]: http://flight-manual.atom.io/using-atom/sections/github-package/#branch "Switching branches in Atom"
[3]: http://flight-manual.atom.io/using-atom/sections/github-package/#pull "Update branch in Atom"

## 2. Switch to a new branch

Create a new branch [*][4]

You can name the branch whatever you like.  I typically name it after the new Greyhound.

[4]: http://flight-manual.atom.io/using-atom/sections/github-package/#branch "Creating new branches in Atom"

## 3. Add the Greyhound's 3 Files

The image files can be added outside of Atom by just copying them to their respective folders.
Make sure the thumbnail image has been properly cropped and sized!

You can add the Greyhound's bio file by right clicking on the `_greyhounds` folder in the project view on the left side of Atom, and selecting "New File".  Then type the name of the file and press `Enter`.
The name of the file should be the Greyhound's name in all lowercase with the extension `.md`, e.g. Sleepy's file is `sleepy.md`.

You can also copy the template Greyhound bio file, `_greyhound.md` from the `script` folder.

## 4. Edit the Greyhound's bio file

Each Greyhound bio file follows a similar template, which is:

```
---
layout: greyhound
title: Greyhound's name
date: Date of entry, YYYY-MM-DD
category: available, adopted, or deceased
color: Color
dob: Date of birth, YYYY-MM-DD
pic: name of picture file including extension
sex: male or female
---

I've just arrived!
```

The information between the `---` are this Greyhound's attributes, e.g. color, sex, etc.
Everything after the second `---` is the Greyhound's blurb or bio.
As mentioned before, this is a special text file, and needs a special syntax to do things like make text bold or italicized.  The syntax is known as [Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

Here is an example Greyhound bio

```
---
layout: greyhound
title: Speedy
date: 2017-01-31
category: available
color: Blue
dob: 2015-05-15
pic: speedy.jpg
sex: female
---

I'm the _fastest_ Greyhound **alive**!
```

Save the bio file once it has been filled out [*][5]

[5]: http://flight-manual.atom.io/getting-started/sections/atom-basics/#editing-and-saving-a-file "Editing and Saving files in Atom"

## Commit the Greyhound's 3 files

Stage the files [*][6]

Create a commit [*][7]

And "push" the commit [*][8]

[6]: http://flight-manual.atom.io/using-atom/sections/github-package/#stage "Staging files in Atom"
[7]: http://flight-manual.atom.io/using-atom/sections/github-package/#commit "Create a Commit in Atom"
[8]: http://flight-manual.atom.io/using-atom/sections/github-package/#push "Push commits in Atom"

## Create a Pull Request in GitHub

After pushing your commit, you should now see a banner when you visit the website's GitHub page that asks if you would like to "Compare and Pull Request".  Click this button and then Click the "Create Pull Request" button.

If you do not see this banner, follow these [instructions](https://help.github.com/articles/creating-a-pull-request/#creating-the-pull-request) to create your pull request.

## You're Done!

Now you just need to wait for a website admin to review your changes and accept them :smile: