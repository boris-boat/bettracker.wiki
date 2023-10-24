<img src="https://img.shields.io/azure-devops/build/navipartner/c3cb6e35-0ff1-45a4-aa59-5ad909711fc3/47/master">

# Dragonglass

Dragonglass is the central component of the NP Retail POS front-end. Dragonglass is based on React and Redux. This repo contains all source code required to build Dragonglass bundle to include in controladdin component in AL.

1. [ Description. ](#desc)
2. [ Usage tips. ](#usage)

<a name="desc"></a>
# Introduction

Dragonglass is a [monorepo](https://en.wikipedia.org/wiki/Monorepo) that contains several modules, with various degrees of interdependency. Monorepo structure allows individual components to be developed in a relative isolation from one another and allows a lot of flexibility in workflow configuration.

## Package and dependency management (pnpm)

Dragonglass uses [**pnpm**](https://pnpm.js.org/) to manage dependencies, instead of plain npm. Using a simple package manager to handle a monorepo would cause too much manual work around maintenance and configuration. Pnpm is very powerful when it comes to managing a single dependency repository for the entire monorepo, which simplifies installation (one install task instead of one per package) and saves time during development.

It's just important to remember not to type `npm` but `pnpm` instead. Syntax is the same for most of the tasks.

Instead of:

```powershell
npm install foo-bar --save-dev
```

... you just type:

```powershell
pnpm install foo-bar --save-dev
```

Still, it's highly recommended to get familiar with what else pnpm can do. Check it out:
https://pnpm.js.org/

## Language (TypeScript and JavaScript)

Dragonglass uses both TypeScript and JavaScript. TypeScript is preferred, and should be used if possible. Helper packages (workflows, front-end-async, transcendence, etc.) are all maintained in pure TypeScript. React package is at this time in JavaScript. Over time, all packages will be moved to TypeScript.

Rules are:
| Action | Choice |
|--------|--------|
| Add a new satellite package | TypeScript |
| Add a new feature to an existing satellite package | TypeScript |
| Add a new feature to core React package | JavaScript |

## Unit Testing (Jest)

Unit tests are all written in [**Jest**](https://jestjs.io/). Jest is supported for both TypeScript and JavaScript, and writing tests in Jest is - as Jest advertises on their web page - delightful. It's really easy, takes no time to get started, and is highly encouraged. When you add a new class or a new function or something, write a unit test for it immediately.

# Getting Started with Development

To started developing or contributing to the Dragonglass repo, follow these instructions:

1. Clone this repo. Click **Clone** and then follow instructions, or run the following command:
    ```git clone https://navipartner.visualstudio.com/DefaultCollection/Dragonglass/_git/dragonglass```

2. If TypeScript is not yet installed on your machine, you must install it globally:

    ```powershell
    npm install typescript --global
    ```

3. If pnpm is not yet installed on your machine, you must install it globally:

    ```powershell
    npm install pnpm --global
    ```

4. After pnpm is installed, simply run `pnpm multi install` in the root of the cloned repo.
   
5. Enable automatic running of tasks in Visual Studio Code. To do this, run Visual Studio Code, then on the Command Palette run `>Tasks: Manage Automatic Tasks in Folder` and then choose `Allow Automatic Tasks in Folder`. Then restart Visual Studio Code.

Congratulations! You now have a working local repo of Dragonglass. Happy coding!

# Contributing

Not many rules for the time being, except for these:

## Don't include `package-lock.json` (obsolete, but leaving this for posterity)

In the days of npm, there were a `package-lock.json` per package. Unfortunately, for some reason, running an `npm-install` could result in dependency issues that npm couldn't resolve in another way than deleting `package-lock.json` and then installing dependencies from scratch. Since this invalidates the purpose of `package-lock.json` (which should be checked-in to guarantee that all machines have the same dependency tree at all times) another solution had to be found. One was not to include `package-lock.json` in git and have every developer rebuild the dependency tree from scratch every time they want to either build a new development environment from scratch or to refresh an existing one. The only downside of not checking in `package-lock.json` was that `npm install` would take more time to install everything.

However, since Dragonglass switched over to pnpm for package management, and since pnpm doesn't generate (or in any way use) `package-lock.json` (it maintains its own `pnpm-lock.yaml`) this section is largely obsoleted.

But, if anyone ever decides to switch over from pnpm to another tool which is npm-based, then consider the issues that `package-lock.json' poses. Don't commit it git in do it at any level, from any of monorepo packages! At this time, the repo is configured to .gitignore this file across the monorepo structure. Don't change it, it will break the installation and build process!

More info:
- https://dev.to/gajus/stop-using-package-lock-json-or-yarn-lock-3ddi
- https://github.com/npm/npm/issues/20603

# Deploying Dragonglass bundle into NP Core

Dragonglass is a separate project and separate repository than NP Core, however Dragonglass is not a separate product. It is an integral part of NP Core and all changes in Dragonglass must eventually end up in NP Core.

NP Core uses Dragonglass bundles - the compiled output from Dragonglass repository, that's compiled and bundled by Webpack. Thankfully, all of this is fully automated.

To build Dragonglass bundle files and include them in NP Core, follow this procedure:

1. Clone the NpCore repository somewhere, preferably on the same level as Dragonglass repository. If Dragonglass is in `C:\Git\Dragonglass` then NpCore should be in `C:\Git\NpCore`. This is just a suggestion, the procedure described in here works with any kind of configuration. This configuration explained in this point is simply a preferred configuration.
2. Before moving on with next steps, every time you want to update NP Core, open NP Core workspace in VS Code, make sure you are checked out into `master` branch, pull all the latest changes from remote, then create a new branch. This branch will be used for your PR that you will create. Remember, NP Core uses PR-based workflow and you must create PRs for all changes! Read more about how to contribute to NP Core in NP Core project landing page and Wiki.
3. Before including a new bundle in NP Core make sure to increase the version number in Dragonglass. Open `version.js` file and follow the instructions inside about how to increase the version number.
4. When ready to deploy Dragonglass to NpCore, from the root of Dragonglass workspace run this:
   `gulp prepare --target ../NpCore`
   (the target argument specifies the relative path of the NpCore repository in respect to Dragonglass repository)
   This step has created bundle files and copied them into the NpCore repository.
5. Now, open the NP Core workspace in another instance of VS Code, make sure that Git has picked up your changes, make sure that you are in the new branch (you should have created it in step 2!). Then, commit the changes, push your branch, and create the PR.
6. When creating a pull request for NP Core make sure to include its work item ID number. This is a required pipeline check which will block the PR if it isn't set. To create a work item open Microsoft Dynamics NAV application on your pc. Find the case you are making a pull request for and open it. In the top navigation switch from Home to Actions tab. Click on "Create as DevOps Work Item" and then "OK" in the modal window that will open. You will be redirected to a DevOps page for that work item which will have a work item ID written in a couple of places (e.g. "USER STORY 5543"). Copy the ID (in this case 5543) into Work Items field on your pull request page.
7. Make sure to set auto complete for your PR with "squash commit" and "delete the source branch" checked.

This procedure described above is also covered in a video recording of a call where this is explained through demonstration. The recording is available here: https://web.yammer.com/main/threads/eyJfdHlwZSI6IlRocmVhZCIsImlkIjoiMTM1ODkwMTU4Mzc0MDkyOCJ9.
