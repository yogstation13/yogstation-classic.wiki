# Guide for new contributors

Since you now have access to our repository, you can download that using Git. If you are familiar with Git command line that is good. If you are not, you might be more comfortable with [Git Extensions](http://gitextensions.github.io/).

If you are not already in our coder chat - *BUG US ABOUT IT*! You need to be there so we can coordinate efforts.

## Learning SS13 code

1. [Must learn basics for learning the IDE and more](http://www.ss13.eu/wiki/index.php/Understanding_SS13_code)
2. [For those familiar with coding - learn about Byond data structures](https://tgstation13.org/wiki/SS13_for_experienced_programmers)

## Reporting

If someone reports a bug in game or on the forum, report it in the [issues tracker](https://gitlab.com/Alek2ander/yogstation/issues). That way we can all see what is happening.

## Working with our code

Developers working on the repository need to work through this step by step when adding new features or bugfixes.

1. Checkout "dev" branch
2. Pull latest changes from git
3. Create a new branch (should be reasonably named, like feature-new-hat or fix-medical-pies)
4. Make your code changes and test
5. Commit your changes
6. Push your changes to the remote (server)
7. Create a [Merge Request](https://gitlab.com/Alek2ander/yogstation/merge_requests)... The request should be from "your-new-branch" branch with the target "dev" branch.
8. Your change will be tested and merged onto the dev branch. When a merge is made a council member or head coder will update the dev branch onto the master branch and it will be updated onto the live server. For the most part, you do not need to care about the master branch.