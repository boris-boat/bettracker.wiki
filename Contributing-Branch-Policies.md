# Branch policies

Dragonglass enforces some branch policies, and this document explains what they are and how to survive if you happen to clash with one of them.

## The `master` branch policy

Dragonglass repository uses [Trunk Based Development](https://trunkbaseddevelopment.com/). Committing straight to master is not only allowed, it is encouraged. Unless you have a very strong reason to create a branch, just keep working in master.

We trust our developers, we can review code post-factum, we value speed and efficiency over bureaucracy. No code from master branch is automatically deployed, so there is no need for any unnecessary safety nets that slow down the development flow.

The `master` branch is the trunk.


## Branch names

Sometimes, creating a branch is legitimate. You expect to do some development work that will take longer than a couple of hours, and you may want to collaborate with another developer or share work without affecting the trunk. If you need to create a branch, then these rules apply.

You cannot create branches with arbitrary names. Branch names must be structured into folders that belong to either `feature` or `user` group.

These names are allowed:

```
feature/<feature_name>
user/<your_user>
bug/<bug_description>
chore/<description>
release/<version>
```

Also, for admins, these names are allowed:
```
build/<build_configuration>
```

> _Note:_ Build branches are used to facilitate building specific configurations, such as production, al, al production, and such. Those branches will describe what they are in their README.md files.

Even though it is not strictly enforced, you are highly encouraged to name branches like this:

```
feature/<feature_name>
features/<feature_name>/#case
user/<user_name>/#case
```

Some examples of good branch names are:

```
feature/npre/#434190
feature/self-service/scrollable
user/npvb/#494949
user/npvb/refactoring-dragonglass-workflows
chore/fix-eslint-warnings
release/2.0.1
```

### What if...

What if you create a branch with an invalid name? Locally, you can do it, but when you try to push, you'll get a very cryptic message:

![image.png](/.attachments/image-373d9415-7a43-453d-8073-bb85b67290e2.png)

It has nothing to do with running 'Pull' - you can `git pull` until kingdom come, that will not help. When you see this message, remember to rename your local branch to something that starts with `feature/` or `user/` and then push your branch to the server.

### How was this done?

In case anyone ever wants to change these policies, this is the article that explains it:
https://docs.microsoft.com/en-us/azure/devops/repos/git/require-branch-folders

Also, here is the script I ran:

```
tf git permission /deny:CreateBranch /group:[Dragonglass]\Contributors /collection:https://dev.azure.com/navipartner/ /teamproject:Dragonglass /repository:dragonglass
tf git permission /allow:CreateBranch /group:[Dragonglass]\Contributors /collection:https://dev.azure.com/navipartner/ /teamproject:Dragonglass /repository:dragonglass /branch:feature
tf git permission /allow:CreateBranch /group:[Dragonglass]\Contributors /collection:https://dev.azure.com/navipartner/ /teamproject:Dragonglass /repository:dragonglass /branch:user
tf git permission /allow:CreateBranch /group:[Dragonglass]\Contributors /collection:https://dev.azure.com/navipartner/ /teamproject:Dragonglass /repository:dragonglass /branch:bug
tf git permission /allow:CreateBranch /group:"[Dragonglass]\Project Administrators" /collection:https://dev.azure.com/navipartner/ /teamproject:Dragonglass /repository:dragonglass /branch:release
tf git permission /allow:CreateBranch /group:"[Dragonglass]\Project Administrators" /collection:https://dev.azure.com/navipartner/ /teamproject:Dragonglass /repository:dragonglass /branch:build
tf git permission /allow:CreateBranch /group:"[Dragonglass]\Project Administrators" /collection:https://dev.azure.com/navipartner/ /teamproject:Dragonglass /repository:dragonglass /branch:master
```