# Language

Every documentation, code commentaries, and implementation shall be in **English exclusively**. 

# Wiki and README format

All wiki pages and the project README must be written in markdown. If you are looking for a smooth markdown editor, [typora](https://typora.io/) is a good option. 

# How to use git

## Git flow

### Repository organisation

We decided to use the git flow workflow. It is a clean way to interact with a git project and creating branches. 

The project will be devided into these branches:

**main**: this branch is the product, it is protected and you should <ins>never</ins> push on it directly (you will not have the access anyway, but it is just a friendly reminder)

**Dev**: it derives from the main branch, this is where all the improvements of the project are made. All the feature branch will derive from this one.

**Feature/branch**: Every new feature will be created on its specific branch derived from dev. The merge with the dev branch must be done through a pull request. 

**Release**: this branch will be used to go from the dev to the main. Every time we want to update the product from the dev, we will create a release branch from the dev that will manage conflicts with the main.

![Workflow Gitflow – Branches de livraison](https://wac-cdn.atlassian.com/dam/jcr:8f00f1a4-ef2d-498a-a2c6-8020bb97902f/03%20Release%20branches.svg?cdnVersion=1841)

### How to interact with the repository

#### Install and init git flow

##### Installation:

````bash
sudo apt install git-flow
````

##### initialisation

If it is your first time using git flow on this project: 

- clone the project
- locally do:

````bash
git flow init
````

and press enter **until they ask you for development branch** and put **dev** instead of development. 

And you are good to go !! :)

#### Work on a feature

Git flow is available on the git command.

Let's say you want to add a feature, do the following:

````bash
git flow feature start <name of the feature>
````

This will create a feature branch derived from dev. 

You can now start developing your feature branch using classic git commands (``pull add push commit``). Once it's done you have 2 possibilities:

##### Case 1: you know how to use git flow and you are comfortable with it

````bash
git flow feature finish <name of the branch>
````

This will merge it in the dev branch  **locally** and delete the feature branch **locally and remotely**. If it does not delete the feature branche, please feel free to do it yourself. 

The last step is to push your local modifications to the server. 

##### Case 2: you don't know how to use git flow or/and you are not comfortable with it:

- Push your latest modification on your feature branche
- Create a pull request on github
- Ask the administrator for a review and let him merge your modifications remotely
- Once the PR is merged, delete your branch locally, then remotely
- Pull the dev branch.

#### Create a release

When you want to create a release do 

````bash
git flow start release v<name of release (generally version number)>
````

This will create the intermediate branch between dev and main (it is derived from dev though), that will allow you to fix all the conflicts between dev and main before merging. 

Once you're done with the fixing

````bash
git flow finish release v<name of release (generally version number)>
````

And this will merge the release in the main **localy** and delete the branch.

**IMPORTANT**: do not forgot the "v" at the beginning of the release name. 

### Git GUI

The above workflow can be a bit tricky to undersand and can be a little counter intuitive. To help with that, we highly advise you to use a git GUI. 

The GUI [gitKraken](https://www.gitkraken.com/) is efficient and implements git flow and is user friendly.