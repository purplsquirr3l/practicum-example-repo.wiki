# Modified GitFlow

For this project, we will be using a modified version of GitFlow, which is a branching model for Git.

One of the great things about GitFlow is that it makes parallel development very easy by isolating new development from finished work. New development (such as features and non-emergency bug fixes) is done in **feature branches** and is only merged back into the main body of code when the developer(s) is happy that the code is ready for release. If you need to switch from one task to another, all you need to do is commit your changes and then create a new feature branch for your new task. When that task is done, just checkout your original feature branch and you can continue where you left off.

Another advantage to using **feature branches** is that they make it easier for two or more developers to collaborate on the same feature since each feature branch is a sandbox where the only changes are the changes necessary to get the new feature working. That makes it very easy to see and follow what each collaborator is doing.

As new development is completed, it gets merged back into the **develop** branch, which is a staging area for all completed features that haven’t yet been released. So when the next release or feature is branched off of develop, it will automatically contain all of the new stuff that has been finished.

Finally, in the modified version of GitFlow that we are using, whenever a release is finished, the **develop** branch is merged into **main**. The **main** branch tracks released code only, and the _only_ commits to **main** are merges from the **develop** branch.

Here is a visual representation of this process:

![Modified GitFlow process](./images/modified_gitflow.png "Modified GitFlow process")
