This is a brief guide for contributing to LoopBack projects.

### How to contribute code

1. Open an issue on GitHub to discuss your desired feature or bug.
 - **bugs** 
  - a failing test is the easiest way to reproduce your bug and prove it is fixed
  - patch the latest version first, then submit a separate patch to port the fix to an older version
 - **features**
  - include tests that cover the entire feature
  - add integration tests to the [sls-sample-app](https://github.com/strongloop/sls-sample-app)
2. Fork and create a pull request.
3. Request a code review. Add a specific commiter to speed up this process. (eg. `@ritch`, `@raymondfeng`).
 - If you want to contribute, but don't know where to start: try reviewing some pull requests.
4. Make any requested changes and push to your fork.
 - make sure your changes are still based on the latest code (eg. `git rebase upstream/master`).

### How to report a bug

 * Search [existing issues](https://github.com/strongloop/loopback/issues).  It's possible someone has already
   reported the same problem.
 * Make sure you have a [GitHub account](https://github.com/signup/free)
 * Create a [new issue](https://github.com/strongloop/loopback/issues) for the bug:
   * Clearly describe the issue including steps to reproduce.
   * Make sure you fill in the earliest version that you know has the issue.

### Submit a pull request

Follow the [GitHub Flow](http://scottchacon.com/2011/08/31/github-flow.html).

 1. Create a GitHub issue for large changes and discuss the change there before
    coding. You can skip this step and submit the pull request for minor
    changes.
 1. Fork the repository on GitHub.
 1. Create a branch for you change/feature off of the master branch.
 1. Make your change. Remember to update tests as well as code! Always
    run all the tests to assure nothing else was accidentally broken.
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