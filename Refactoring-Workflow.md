Here are the procedural steps in refactoring the code base

1. **Identify a problem** and create a *Todo* item in the [Webshop Project Page](https://github.com/users/kayesokua/projects/3) with the problem's title, reason for the changes, affected file paths, and proposed treatment. This is our template:
```
Organization 📄: Title
Reason ☘: A short rationale for the changes
Scope 🔁: Provide affected files (file paths) for the changes
To-dos 📔: Create your proposed treatment to the problem (ex. restructuring folders, decomposing methods, etc.)
```
2. **Discuss Plan**:  Consult with a collaborator to review and finalize the plan, converting the to-do item into an issue to make it official.
3. **Write tests** (if possible): Create tests to ensure the code still works as expected before making changes.
4. **Refactor**: Create a feature branch and start refactoring changes. Write meaningful commit messages per file/group of files or elaborate changes with a separate comment. See examples:
```
git commit -m "Defined a config class for setup"
git commit -m "Fixed filename spelling error"
git commit -m "Simplified expressions and renaming function names in auth module"
```
Alternatively, you may elaborate the changes by adding a separate comment.

5. **Re-run tests** (if available): Verify that everything still works as expected.

6. **Review**: Create a pull request and request a review from a collaborator after completing refactoring. Once its approved, you make finish the feature on your git.