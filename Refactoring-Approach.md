Since we are at the early stage of developing a webshop template for beginners, our refactoring approach is "Preparatory Refactoring".

1. **Identify a problem** and create a *Todo* item in the [Webshop Project Page](https://github.com/users/kayesokua/projects/3) with the problem's title, reason for the changes, affected file paths, and proposed treatment. Here's an example:
```
Organization 📄: Create a Refactoring Workflow
Reason ☘: So as not to aimlessly rewrite code, we will create this workflow which will be a guide to help make improvements in small amounts and reduce the risk of introducing errors
Scope 🔁: This mainly will affect our process of developing the application.
To-dos 📔: Using this resource as a reference https://martinfowler.com/articles/workflowsOfRefactoring/ to make a decision.
```
2. **Discuss Plan**:  Consult with a collaborator to review and finalize the plan, converting the to-do item into an issue to make it official.
3. **Write tests**: Create tests to ensure the code still works as expected before making changes.
4. **Refactor**: Create a feature branch and start refactoring changes. Write meaningful commit messages per file/group of files or elaborate changes with a separate comment. See examples:
```
git commit -m "Defined a config class for setup"
git commit -m "Fixed filename spelling error"
git commit -m "Simplified expressions and renaming function names in auth module"
```
Alternatively, you may elaborate the changes by adding a separate comment.

5. **Re-run tests** (if available): Verify that everything still works as expected.

6. **Review**: Create a pull request and request a review from a collaborator after completing refactoring. Once its approved, you make finish the feature on your git.