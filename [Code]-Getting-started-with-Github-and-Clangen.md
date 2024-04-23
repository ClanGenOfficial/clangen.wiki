# Getting started on Github

1. Make a GitHub account.
2. Set up GitHub Desktop.
- Install Git. 
- Install GitHub Desktop.
- Log into GitHub in GitHub Desktop.

(Optional) Git may be set to sign your commits with your email. If you would like your email to remain anonymous, see <Setting your commit email address on GitHub> and <Configuring your global author information>

3. Create a fork of Clangen

A fork is a new repository that is a copy of an existing repository. By making a fork, it becomes easier to sync your code with any changes from the main Clangen repository. Changing things on your fork will not affect the main Clangen repository in any way. In fact, unless you are a Senior Contributor, it is _impossible_ for you to accidentally commit to the main Clangen repository.

You can create a fork from GitHub Desktop:
<Forking a repository>

A branch represents a lineage of changes. You should make a new branch to track the changes you make from the base game.

# WIP, need explanation of how to load multiple upstream forks onto your branch 

You can make a branch from GitHub Desktop:
<Creating a branch>

    Make your changes!
    Commit your changes and push your changes using GitHub Desktop.

<Write a commit message and push your changes>


# FAQ
What’s the difference between Git, GitHub, and GitHub Desktop?
> Git is the actual software used to manage versions. It has a CLI (command line interface), meaning that to use it normally, you have to type commands into the console on your computer. GitHub is a website that hosts git repositories. GitHub Desktop is a GUI (graphic user interface) for Git that integrates with GitHub. This means that it will allow you to use Git and GitHub by clicking buttons with your mouse.

Why should I use Git?
> You can keep track of any changes you’ve made, it makes it easier to integrate changes, and you have a backup in case something goes wrong with your computer. Also, this is what the CLangen project uses.

Can’t I just upload my files from the GitHub website in my browser?
> You can, but we don’t recommend it. It has some size limits, and it can make it much harder to merge your code later.

What’s the difference between a fork and branch?
> Let’s compare repositories to trees. Imagine that the Clangen repository is one of these trees. The Clangen tree has several branches representing its changes and history. A fork is like a copy of the Clangen tree. This fork has its own branches, which may end up growing differently from the branches on the original tree.