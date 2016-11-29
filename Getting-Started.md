## Prerequisites
Getting started is quite simple. First make sure you've setup Snyk for your VSTS account:

 * [Install Snyk task for VSTS](https://marketplace.visualstudio.com/items?itemName=jessehouwing.vsts-snyk)
 * [Register tour Snyk API Token](https://github.com/jessehouwing/vsts-snyk-task/wiki/How-to-Setup-Snykio-Endpoint)
 * [Make sure you've installed Node on your build server](https://nodejs.org/)
 * Run `snyk wizard` on your project and commit the resulting policy to your source control repository.

Now both your account and your project are ready to use Snyk.

## Setup CI/CD
Open your CI build and click **Add Task**, select the **Snyk** task from the Utility category. Drag the task to the correct spot in your workflow, this should be **after** you've restored your dependencies (e.g. after calling `npm install`).

Set:
 * Path to projects: `$(Build.SourcesDirectory)\`
 * [x] Protect
 * [x] Test
 * Authentication Type: **Service Endpoint**
 * [x] Advanced\Fail build

Save your build.

This will protect your projects from any known vulnerabilities at the time of build.

To be notified of any vulnerabilities after your project has been released, you can setup Snyk to call **Monitor** either as part of your release build or as part of a Release pipeline.

In the first case also set:
 * [x] Monitor
 * Branches: `master`

In the second case open your release workflow, in your last environment click **Add Task**, select the **Snyk** task from the Utility category. Drag the task to the correct spot in your workflow.

Set:
 * Path to projects: `$(System.DefaultWorkingDirectory)/LinkedBuild/`
 * [ ] Protect
 * [x] Test
 * [x] Monitor
 * Branches: `        `
 * Authentication Type: **Service Endpoint**
 * [x] Advanced\Fail build
