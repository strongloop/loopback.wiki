1. Add the `wrong-repo` and `triage` labels
2. Determine who can deal with the issue
  - @sam-github for SLC related issues
  - @jtary for Arc related issues
2. Ping them in the comments
  - @sam-github|@jtary Are you the right person to look at this issue?
  - If not the right person, @person the next person you deem responsible for the issue
3. Create a new issue in the correct repo
  - Create a link to the original issue
  - Copy and paste the description from the original issue into the new issue
  - Add `bug` label
  - Assign the issue to @sam-github or @jtary
4. Put a link to the new issue in the original issue
  - ie) Direct the user to the newly created issue
5. Remove `triage` label
6. Close the original issue in LoopBack

---

#### What should be marked as `wrong-repo`?

Any issues in any LoopBack repos that are not LoopBack specific.

@jtary
- Arc

@sam-github
- SLC
- Node.js issues that have nothing to do with LoopBack
- NPM (npm install -g doesn't work)
- PM/Strong-agent
- Build errors
- OS issues
- License