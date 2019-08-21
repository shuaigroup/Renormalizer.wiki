You can hardly use `Git` effectively if you don't have any idea how it works. There are several ways for you to learn:
- Read the first 3 chapters of the [*Pro Git* book](https://git-scm.com/book/en/v2).
- Read all of [Git tutorial by Xuefeng Liao](https://www.liaoxuefeng.com/wiki/896043488029600) which is in Chinese.

---

Now I assume you know how to use `Git`.


The protocol for development is very similar in all `Git` projects. Let's start with the first rule:
### **DO NOT PUSH TO THE MASTER BRANCH**.

For a large project, this rule must be followed even for the owner of the project.

If nobody is allowed to push to the master branch, how is it possible to develop the code in the branch?
The code in the master branch is updated by *merging* commits from other branches. 

Suppose now you have just cloned the whole package and are in the master branch, 
the first thing you need to do is to create a new branch for yourself and switch to that branch.
This can be done in a single command assuming you wish to name the new branch `develop`:
```
git checkout -b develop
```
Now you can make any modifications you like and commit them to your branch.
**After** you have committed all you what, you can merge all changes to the master using the following procedure.

1. Push your local branch to the `GitHub` server:
    ```
    git push origin develop
    ```
2. Create a *Pull Request (PR)* for your branch. This is done in the `GitHub` web pages. Near the button to choose the currently shown branches you can find another button called `New pull request`.