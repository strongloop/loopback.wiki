- STR = Steps-to-reproduce
- PR = Pull request

---

This is a formal guide on what to do when you run into issues while using LoopBack.

- [1. Determine the issue type](https://github.com/strongloop/loopback/wiki/Issues#1-determine-the-issue-type)
- [2. Report the issue using an appropriate channel](https://github.com/strongloop/loopback/wiki/Issues#2-report-the-issue-using-an-appropriate-channel)
- [3. Wait for a response](https://github.com/strongloop/loopback/wiki/Issues#3-wait-for-a-response)

####1. Determine the issue type

- [Question](https://github.com/strongloop/loopback/wiki/Issues#question)
- [Feature request/enhancement request](https://github.com/strongloop/loopback/wiki/Issues#featureenhancement-request)
- [Bug report](https://github.com/strongloop/loopback/wiki/Issues#bug-report)

####2. Report the issue using an appropriate channel

We officially support multiple channels for specific purposes. Please choose the **SINGLE** most appropriate channel to report your issue to.

> Please try your best to post issues to the correct repository (ie. post "boot" related issues to `loopback-boot`, "REST" and "remoting" related issues to `strong-remoting`, etc). If you cannot determine which project to report the issue to, post the issue in the LoopBack repository itself.

---

#####Question

- [Google Groups](https://groups.google.com/forum/#!forum/loopbackjs)
- [StackOverflow](http://stackoverflow.com/questions/tagged/loopbackjs)
- [Gitter](https://gitter.im/strongloop/loopback)

> While we support questions through Gitter, we prefer posting to Google Groups so others may benefit from the discussions.

#####Feature/enhancement request

- https://github.com/strongloop/loopback/issues

For feature/enhancement requests related to specific LoopBack dependencies (ie. `loopback-connector-mysql`), please create an issue in the repository itself (ie. https://github.com/strongloop/loopback-connector-mysql/issues).

#####Bug report

If possible, please submit a pull request to http://github.com/strongloop/loopback-sandbox with the steps-to-reproduce (STR) the issue in the message. We want to leverage community support in reproducing issues, meaning we will prioritize issues that include STRs.

- https://github.com/strongloop/loopback/issues - Create an issue and link to the `loopback-sandbox` PR
- https://github.com/strongloop/loopback-sandbox - Submit a PR with the STR for the issue

> We also support links to external GitHub repos (ie. a repository under your own account) for STRs. In this case, just create an issue and link to your repo instead.

For bug reports related to specific LoopBack dependencies (ie. `loopback-connector-mongodb`), please create an issue in the repository itself (ie. https://github.com/strongloop/loopback-connector-mongodb/issues).

---

These are the only channels we officially support, any unlisted channels (such as IRC) are **NOT** supported.

####3. Wait for a response

We actively monitor the officially supported channels and generally respond as soon as possible.

> If your issue turns out to be a question, you will be asked to post on the Google Group mailing list instead. We will then tag the issue with the `question` label and close it immediately.