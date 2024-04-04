# Deploys

We are using https://caprover.com to deploy the app. You can enter our CapRover instance in https://captain.deploy.timeoverflow.org/ to manage some things like: ENV vars, deployments, check the logs, ...

## Deployment strategy
- **Staging:** via CapRover CLI or via CapRover UI
- **Production:** each push to `master` branch is deployed automatically

## Production Release 🚀

> **NOTE** ℹ️ The smaller the release, the easier it gets to collect the changes and the lower the risk it may introduce.

1. Open a pull request from `develop` to `master`. List the introduced pull requests
   in its description: the ones that showed up in the search you did in the previous step. Keep in
   mind this has to be understandable for human beings! And also fun so please,
   consider adding a funny Gif 😂 

   You can take [this pull request](https://github.com/coopdevs/timeoverflow/pull/537) as a good example.

2. [Draft a new release](https://github.com/coopdevs/timeoverflow/releases/new), from the releases section. ⚠️ Make sure
   you select `master` as its target.
 
   As for the version, we follow [semver](https://semver.org/#summary). Unless it's a hotfix,
   increase the minor version. Increase the patch version otherwise.

   Finally, you can copy and paste the description you added in the pull request
   you opened in the step 2. Or use the GitHub _autofill_ feature.

   Now you can "Save draft".

3. Once the pull request in the step 1 passed all checks and no one complained, 
   you can merge it.

4. You can publish the release we drafted in the previous steps. **First, make sure you update it to point to the exact `master` branch's 
   merge commit from the pull request you just merged.**

That's all! Let the 🌏 know! You can for example tweet [from TimeOverflow's account](https://twitter.com/timeoverflow) announcing the version that just got deployed and take the chance to thank the contributors that made it possible.🚀