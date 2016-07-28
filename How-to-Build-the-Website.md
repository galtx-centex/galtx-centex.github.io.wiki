# Info

Our website uses [Jekyll](https://jekyllrb.com/) to build itself, then [GitHub Pages](https://pages.github.com) Uses the built site to serve it to the world :)

Forewarning: Jekyll is only officially supported on Mac and Linux.  It should work on Windows, but is not guaranteed.

# How to Build the Website

## 1. Getting the Code

The website's code is hosted in a Git repository at [github.com](https://github.com/gpa-centex/gpa-centex.github.io).

To download the code you will need to install [Git](https://git-scm.com/) on your computer.  GitHub has created a very useful [app](https://desktop.github.com/) to use Git on your desktop.  I highly recommend using it.

Now to download the code.  If you have installed GitHub's desktop app, follow [these](https://help.github.com/desktop/guides/contributing/cloning-a-repository-from-github-to-github-desktop/) instructions.  If you have not installed GitHub's desktop app and want to use your computer's terminal instead, follow [these](https://help.github.com/articles/cloning-a-repository/#platform-windows) instructions for Windows and [these](https://help.github.com/articles/cloning-a-repository/#platform-mac) for Mac.

## 2. Installing Jekyll

### Mac/Linux

As mentioned above, our site is built with a program called Jekyll.  Before installing Jekyll, you'll need to install a program called [Bundler](http://bundler.io/).  Bundler is a program to keep track of all the packages needed to build the website.

To install Bundler, open your [terminal](http://www.macworld.co.uk/feature/mac-software/get-more-out-of-os-x-terminal-3608274/), copy and paste the commands below verbatim into your terminal window, and press Enter.

```
gem install bundler
```

Next, we'll use Bundler to install the rest of our website's packages.

You'll need to know where in your computer you downloaded the code for this step.  I believe the GitHub desktop app can tell you where that is.

Open your terminal again.  We are going to use the `cd` command to _Change Directories_ (go to a different folder) to the _directory_(folder) where you downloaded the website code.  Use the command below as a guide, but replace `Documents/gpa-code/` with your code's downloaded location.

```
cd Documents/gpa-code/
``` 

After completing this command, run the below command.

```
bundle install
```

This last command will download all the packages, including Jekyll, required to build the website.

### Windows

In progress...

See this [post](http://jekyll-windows.juthilo.com/1-ruby-and-devkit/) for now...

## 3. Building the Website

Open your terminal again, use the `cd` command again to change directories to the directory where you downloaded the website code.

Then run the below command

```
bundle exec jekyll serve
```

Some text will show up in the terminal, and in that text a URL that looks like this `http://127.0.0.1:4000/`

Copy and paste that URL into a browser and the website should come up!

This is not the real website, but just a copy running locally on your computer.

When you close your terminal, the website will stop running :)

## Questions?

Feel free to email the website admin at website@gpa-centex.org