Thank you for your interest in contributing to an open source project
administered by StrongLoop.

You can contribute in a number of ways:

  * Report a bug.   

  * After reporting a bug, go one step further and fix it.

  * Ensure that your effort is aligned with the project's roadmap by
    talking to the maintainers, especially if you are going to spend a
    lot of time on it.

  * Adhere to code style outlined in the [Google C++ Style Guide][] and
    [Google Javascript Style Guide][].

  * [Sign your patches](#signing-patches) to indicate that your are
    making your contribution available under the terms of the
    [Contributor License Agreement](#contributor-license-agreement).

  * Submit a pull request through Github.

### How to report a bug

Follow this basic process:

 1. Search [existing issues](https://github.com/strongloop/loopback/issues).  It's possible someone has already reported the same problem.
 1. Make sure you have a [GitHub account](https://github.com/signup/free)
 1. Create a [new issue](https://github.com/strongloop/loopback/issues) for the bug. Clearly describe the issue, including steps to reproduce. Make sure you fill in the earliest version that you know has the issue.

### Submit a pull request

Follow the [GitHub Flow](http://scottchacon.com/2011/08/31/github-flow.html).

 1. Create a GitHub issue for large changes and discuss the change there before
    coding. You can skip this step and submit the pull request for minor
    changes.
 1. Fork the repository on GitHub.
 1. Create a branch for you change/feature off of the master branch.
 1. Make your change. Remember to update tests as well as code! Always
    run all the tests to assure nothing else was accidentally broken. For bugs, adding a failing test and submitting a pull request usually leads to the bug being fixed quickly. For features, include tests that cover the entire feature. For remote / client facing features, include integration tests in the [sample app](](https://github.com/strongloop/sls-sample-app).
 1. Check for unnecessary whitespace with git diff --check before committing.
 1. Make commits of logical units and push them to github.
 1. The commit messages should be descriptive and follow 
    [50/72 format](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html).
 1. Use GitHub's pull requests to submit the patch. Feel free to the pull
    request as soon as you have something partial to show and get reviewed. 
    You can add more commits to your pull request as you are progressing 
    on the implementation.  The title of the pull request should start 
    with "WIP" for "work in progress" when the pull request is not complete 
    yet.
 1. Request a code review. Add a specific commiter to speed up this process. (eg. `@ritch`, `@raymondfeng`).
 1. Make any requested changes and push to your fork. Make sure your changes are still based on the latest code (eg. `git rebase upstream/master`).

### Running Tests

All LoopBack projects follow the same convention for running tests. To run a projects test suite, change to the project's directory and run:

```sh
npm test
```

If a test is failing, you should open an issue on the appropriate repositories GitHub issues page.

## Where to start

If you are looking to contribute to a LoopBack project but aren't sure where to start, we recommend reviewing pull requests. You can find the open pull requests for the core LoopBack project [here](https://github.com/strongloop/loopback/pulls).

We also recommend reading the source before contributing. If something is confusing, poorly documented, poorly commented, or could otherwise be improved: open a GitHub issue and link to the file and line of code with some useful description of what you would like to see or think is missing.