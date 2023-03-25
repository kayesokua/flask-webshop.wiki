Welcome to the Webshop Wiki! This is your go-to place for all the documentation related to our project, including development workflows, coding conventions, and deployment procedures. You will find all the resources you need to get started with collaborating, and we'll make sure to keep this page updated as the project progresses.

## Getting Started

1. Our code management strategy is Feature Branching using Git Flow, so please install git-flow by running `brew install git-flow`.

## Git Workflow Guidelines

Here's a summary of how we would use git version control in our project.

### Creating and Publishing a Feature
Here's a quick guide on starting and publishing your feature branch:

1. First, make sure you are in the dev branch.
```
$ git pull origin develop
```

2. When starting a branch, the prefix "feature/" is included by default. Therefore, you can simply provide a brief description of the changes being made without including the "feature/" prefix. For instance:

```
$ git flow feature start factory-pattern-implementation
```
3. Aim for atomic commits that are less than 400 lines of code for better readability:
```
$ git add application/auth.py
$ git commit -m "Refactor authentication method for better security"
$ git add application/store.py
$ git commit -m "Implement factory pattern for store objects"
$ git add application/templates/home.html
$ git commit -m "Update home page layout"
```
4. When you're ready for a pull request, publish the feature:
```
$ git flow feature publish 'factory-pattern-implementation'
```
Visit the repository to create your pull request. 😊

### Creating and Publishing a Release

1. Make sure your local repository is up to date with the latest changes from the remote repository:

```
$ git pull origin main
```

2. Create a new release branch:
```
$ git flow release start 1.0.0
```
2. Include all the files relevant to the release.

```
$ git add <all-files-to-comit>
$ git commit -m "Bump version number to 1.0.0"
```

3. Finalize the release and merge it back into the main branch:

```
$ git flow release finish 1.0.0
```

4. Push the changes to the remote repository:
```
$ git push origin main
$ git push origin --tags
```
5. Finally, publish the release:
```
$ git push origin 1.0.0
```
6. Visit the repository to verify the release and make it available for users. 😊
