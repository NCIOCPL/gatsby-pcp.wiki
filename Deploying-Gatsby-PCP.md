## Development

Development builds happen automatically using the [Build and Deploy to Develop](https://github.com/NCIOCPL/gatsby-pcp/actions/workflows/dev.yml) workflow. Opening or updating a pull request will fire off the workflow, which will:

- Build the site
- Run the tests
- Deploy the site to the development server in a folder named for the PR (e.g. `pr-123`)

If the PR is marked as ready for review (non-draft) then it will also:

- Run the backstop visual regression tests
- Upload any failures to the server with a link in the PR to view the results

If work is completed but backstop tests are failing, you may need to:

- Have QA verify that the site on the PR is working
- Run the [backstop generation workflow](https://github.com/NCIOCPL/gatsby-pcp/actions/workflows/generate-backstop.yml) against the branch
- Have the developer squash the commit it adds into their own and re-push

That should resolve the problems and allow you to merge the PR into `develop`.

## Test

Test builds should be created from the release branches once all the expected commits for a particular deployment are in the develop branch. 

- Create a `release/vX.X.X` branch (where `X.X.X` is your version number)
- Check out your release branch and `cd` into it
- Run `nvm use`
- Run the command `npm version --no-git-tag-version X.X.X` where `X.X.X` is your version number
- Review the changes and then commit to the release branch with comment `Releasing PCP vX.X.X` and push to origin
- Go to the [Build and Deploy to Test](https://github.com/NCIOCPL/gatsby-pcp/actions/workflows/test.yml) workflow and manually run it, choosing the release branch as the source
- Make sure the release completes successfully 
- If just the Backstop tests fail, download and inspect the failure report. Sometimes a test fails because an image doesn't load quickly enough. In that case you can re-run just the failed tests

## Production

| :warning: Important |
|:----|
| This workflow _requires_ that that there be a fully successful Test deployment for the code you are trying to deploy. If there wasn't you will end up deploying the last version that was successful. |

### Create the release
- Go to the [code page](https://github.com/NCIOCPL/gatsby-pcp) and verify you see your latest commit in the release branch
- Go to the [releases page](https://github.com/NCIOCPL/gatsby-pcp/releases)
- Click the "[Draft a new release](https://github.com/NCIOCPL/gatsby-pcp/releases/new)" button
- Under "Choose a Tag", type in the version number you are releasing in the syntax `vX.X.X`. For example `v1.3.0`. Then hit enter or click the "Create new tag on publish" option.
- For the target choose your release branch, which should match your tag version number.
- For the release title, type in the version in the same syntax
- For the release notes, click the "Generate release notes" button and then clean up as desired
- Make sure this is _not_ set is a pre-release and is set as the latest release
- Click "Publish release"

### Monitor the deployment
- Go to the "[Actions](https://github.com/NCIOCPL/gatsby-pcp/actions/workflows/prod.yml)" tab and look for the "Deploy to Production" workflow that is running
- Monitor that the workflow completes successfully
- If just the Backstop tests fail, download and inspect the failure report. Sometimes a test fails because an image doesn't load quickly enough. In that case you can re-run just the failed tests

### ⏳ Wait ⏳

- After the action completes, wait a few seconds and then check
- If it's not there, give it about 10 minutes and check again
- If you still don't see it:
    - Clear your browser cache
    - Go to Akamai and do a manual fast purge on the PCP CP codes
    - Also try going directly to the URL of a new page as this seems to sometimes force it to update

### Update Develop

Run the following commands to update the develop branch:

```shell
git checkout release/vX.X.X
git pull
git checkout develop
git pull
git merge --no-ff release/vX.X.X -m "Merging release vX.X.X to develop"
git push origin develop
```

### Update Main

Run the following commands to update the main branch:

```shell
git checkout release/vX.X.X
git pull
git checkout main
git pull
git merge --no-ff release/vX.X.X -m "Merging release vX.X.X to main"
git push origin main
```
