In order to get everything done and keep things in sync, the following steps will be used whenever something needs to happen.

### 1. Create a GitHub Issue on the appropriate repository

As soon as it becomes clear that something needs to be changed, whether it is a new feature, bug, improvement, etc, a GitHub Issue should be created in the appropriate repository. The title should include a brief description of the change, usually less than a sentence. The description should have a few sentences describing the change. For bugs, this should include the steps to reproduce the problem, the expected behavior, what actually happens, and optionally a path to fix it. New features and improvements should detail the feature as much as possible. The issue can be labeled with an appropriate label, added to the `resource-website` project, and assigned to a milestone.

Once someone decides to work on it, that person can be assigned to the issue.

### 2. Create a branch for the issue

Once the assigned person begins working on the issue, they should create a branch in their for it. The branch should be named `#[issue number]-[issue title]` with any spaces replaced by underscores. For example, `#19-Merge_the_static_and_dynamic_folders_and_adjust_caddyfile`. This makes it easy to know what branch is used for which issue.

### 3. Create a pull request for the issue

Once the branch is created, a pull request against the main repository should be created, even though the issue is not done yet. This make it easier for others to see progress, leave comments, try it out, etc. The pull request will be automatically updated with new commits to the issue branch.

### 4. Update documentation if changing an API

If any part of the HTTP API is being touched, first flesh out what the changes are and update the documentation for it. This helps to ensure that the documentation matches real life, and helps make a better API that is not tightly coupled to the implementation.

### 5. Write code and make commits

Now that the branch and pull request are all set up, you can start working on the issue. Make sure all code gets committed to the issue branch, ideally in small chunks that are self-contained.

### 6. Comment on the pull request that you are done

At this point, someone will start reviewing your commits and testing your changes. You may be asked to change some things, or asked to explain your reasoning.

### 7. Pull request gets merged!

Once the pull request is merged, the issue is complete. The GitHub Issue can now be closed and your branch deleted. 