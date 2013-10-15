> **NOTE**: This is under development and is not yet official.  Please wait before reading or commenting.

This is a brief guide for contributing to LoopBack projects, including:
* https://github.com/strongloop/loopback
* https://github.com/strongloop/loopback-datasource-juggler
* https://github.com/strongloop/loopback-workspace
* https://github.com/strongloop/loopback-connector-mongodb
* https://github.com/strongloop/loopback-connector-rest
* https://github.com/strongloop/loopback-oracle-installer
* https://github.com/strongloop/loopback-connector-oracle
* https://github.com/strongloop/loopback-clients
* https://github.com/strongloop/strong-remoting-android
* https://github.com/strongloop/loopback-android-getting-started

_Others???_

## Participation guidelines

1. Agree to the contributor agreement.
1. Discuss large changes prior to coding?  _Where? Node Republic?_
1. Follow our JavaScript code style.  For clients, Java, C# code style?

TBD - Add style guide.

### General process 

Do we want to follow the general process outlined in https://github.com/joyent/node/wiki/Contributing-for-Dummies? 

### How to report a bug

 * Search existing issues.  It's possible someone has already
   reported the same problem.
 * Make sure you have a [GitHub account](https://github.com/signup/free)
 * Create a new issue for the bug:
   * Clearly describe the issue including steps to reproduce.
   * Make sure you fill in the earliest version that you know has the issue.

### Submit a pull request

Follow the [GitHub Flow](http://scottchacon.com/2011/08/31/github-flow.html).

 1. Create a github issue for large changes and discuss the change there before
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

### Testing

TBD.

## Where to start

Useful projects a new contributor can take on that aren't too difficult.