SNYK is an open source security platform for finding out vulnerabilities in source code. It further provides severity of vulnerability and classifies them as major minor or critical which might help you in giving an idea on urgency of an issue and approach to take a suitable action. Taking it a step further, it also provides description of the vulnerability, the position in code where the vulnerability is present and providing a fix to that vulnerability. It can be integrated to your Git repositories as well as to the CI/CD pipeline [[how to install]](https://faun.pub/snyk-a-security-platform-introduction-2380c28dbe93). In order to use it there are different approaches:
* UI
* CLI
    > brings [functionality of Snyk](https://docs.snyk.io/introducing-snyk#snyk-products) into your development workflow. You can run the CLI locally, or in your CI/CD pipeline to scan your projects for security issues, including security vulnerabilities and license issues. It is really straight forward to use it. This is the solution in order to integrate it with Jenkins. [more info](https://docs.snyk.io/snyk-cli/getting-started-with-the-cli) to how use cli and which commands it has.
* IDE

It supports a variety of languages and easily integrates leading IDE, repository, CI/CD, runtime, registry, and issue management tools.

<img width="831" alt="Screen Shot 2022-06-06 at 19 00 59" src="https://user-images.githubusercontent.com/23300080/172209228-eadcd240-4dc9-475c-99c4-76cf2b728a9c.png"> 

[more info](https://docs.snyk.io/products/snyk-open-source/language-and-package-manager-support)
### Features

1. To improve control over your tests, you can use the --severity-threshold option for the snyk test command with one of the supported levels: low|medium|high|critical. With this option, only vulnerabilities of the specified level or higher are reported.


2. The enterprise version includes following feature:

  > * License compliance
  > * Jira integration
  > * Rich API
  > * Reports
  > * On prem container registries
  > * Security policy management
  > * Enterprise success plan



