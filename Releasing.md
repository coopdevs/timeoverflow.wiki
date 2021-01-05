# Releasing

## Preparing the release :memo:  

1. Identify all pull requests that got merged into develop since the last release.

You can look at the [date of the last release](https://github.com/coopdevs/timeoverflow/releases) and use it to [filter pull requests](https://github.com/coopdevs/timeoverflow/pulls?utf8=%E2%9C%93&q=is%3Apr+merged%3A%3E2018-09-04T16%3A41%3A00%2B02%3A00+sort%3Aupdated-desc+) putting the date into the filter box like this: `is:pr merged:>2018-09-04T16:41:00+02:00`.

Alternatively, and without any manual and error-prone steps, you can run the following command to list the pull request URLs:

```sh
git checkout master
git fetch --tags
git checkout develop
git pull develop
latest=$(git tag --sort="v:refname" | tail -1); git log "$latest.." --merges --oneline | grep -oP "Merge pull request #\K[0-9]+(?= from)" | while read n; do echo https://github.com/coopdevs/timeoverflow/pull/$n; done
```
:warning: These commands may not include dependabot's PRs like https://github.com/coopdevs/timeoverflow/pull/574. We'll need to investigate this further. In the meantime, you can check them manually.

Pro tip: the smaller the release, the easier it gets to collect the changes and the lower the risk it may introduce.

2. Open a pull request from `develop` to `master`. List the introduced pull requests
   in its description: the ones that showed up in the search you did in the previous step. Keep in
   mind this has to be understandable for human beings! And also fun so please,
   consider adding a funny Gif :joy:

   You can take [this pull request](https://github.com/coopdevs/timeoverflow/pull/537) as a good example.

3. [Draft a new release](https://github.com/coopdevs/timeoverflow/releases/new), from the releases section. Make sure
   you select `master` as its target.
 
   As for the version, we follow [semver](https://semver.org/#summary). Unless it's a hotfix,
   increase the minor version. Increase the patch version otherwise.

   Finally, you can copy and paste the description you added in the pull request
   you opened in the step 2.

   Now you can "Save draft".

4. Once the pull request in the step 2 passed all checks and no one complained, 
   you can merge it.

## Publishing the release :white_check_mark: 

5. You can publish the release we drafted in the step 3. **First, make sure you update it to point to the exact `master` branch's merge commit from the pull request you just merged.**

6. Switch to the command line and update your local repo's `master` branch. With
   the following commands:

   ```shell
   $ git checkout master
   $ git fetch --tags
   $ git pull
   ```

## Deploying to production :rocket: 

7. Now is the time to do a backup. Yes, it is still manual :sweat:

8. You are good to deploy to production. To do so run the following
   command:

   ```shell
   $ bundle exec cap production deploy
   ```

## Letting the :earth_asia: know

Tweet [from TimeOverflow's account](https://twitter.com/timeoverflow) announcing the version that just got deployed and take the chance to thank the contributors that made it possible. Don't forget to do the same in [community.coopdevs.org](http://community.coopdevs.org/).

