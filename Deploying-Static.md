## Development

Development builds happen automatically using the [Dev](https://github.com/NCIOCPL/cgov-static/blob/develop/.github/workflows/dev.yml) workflow. Unlike many of our other repositories, opening or updating a pull request _**will not**_ fire off the workflow. Instead, merging a pull request into `develop` will fire the workflow. We deemed it unnecessary to have a full development setup that would create a subdirectory on the development site for testing for each PR.

## Test

There is no test environment for this site.

## Production

| ℹ️ Note |
|:----|
| We don't use release branches for cgov-static. We're basically just making sure that the code in `develop` gets to `main`. |

### Update Main

Run the following commands to update the main branch:

```shell
git checkout develop
git pull
git checkout main
git pull
git merge --no-ff develop -m "Merging vX.X.X release to main"
git push origin main
```

### Monitor the Deployment
- Go to the "[Actions](https://github.com/NCIOCPL/cgov-static/actions/workflows/prod.yml)" tab and look for the "Build and Deploy to Production" workflow that is running
- Monitor that the workflow completes successfully

### Create the release
- Go to the [code page](https://github.com/NCIOCPL/cgov-static) and verify you see your latest commit in the main branch
- Go to the [releases page](https://github.com/NCIOCPL/cgov-static/releases)
- Click the "[Draft a new release](https://github.com/NCIOCPL/cgov-static/releases/new)" button
- Under "Choose a Tag", type in the version number you are releasing in the syntax `vX.X.X`. For example `v1.3.0`. Then hit enter or click the "Create new tag on publish" option.
- For the target choose the `main` branch
- For the release title, type in the version in the same syntax
- For the release notes, click the "Generate release notes" button and then clean up as desired
- Make sure this is _not_ set is a pre-release and is set as the latest release
- Click "Publish release"
