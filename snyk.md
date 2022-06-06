SNYK is an open source security platform for finding out vulnerabilities in source code. It further provides severity of vulnerability and classifies them as major, minor or critical which might help you in giving an idea on urgency of an issue and approach to take a suitable action. Taking it a step further, it also provides description of the vulnerability, the position in code where the vulnerability is present and providing a fix to that vulnerability. It can be integrated to your Git repositories as well as to the CI/CD pipeline [[how to install]](https://faun.pub/snyk-a-security-platform-introduction-2380c28dbe93). In order to use it there are different approaches:
* UI
* CLI
    > brings [functionality of Snyk](https://docs.snyk.io/introducing-snyk#snyk-products) into your development workflow. You can run the CLI locally, or in your CI/CD pipeline to scan your projects for security issues, including security vulnerabilities and license issues. It is really straight forward to use it. This is the solution in order to integrate it with Jenkins. [more info](https://docs.snyk.io/snyk-cli/getting-started-with-the-cli) to how use cli and which commands it has.
* IDE

It supports a variety of languages and easily integrates leading IDE, repository, CI/CD, runtime, registry, and issue management tools.

<img width="831" alt="Screen Shot 2022-06-06 at 19 00 59" src="https://user-images.githubusercontent.com/23300080/172209228-eadcd240-4dc9-475c-99c4-76cf2b728a9c.png"> 

[more info](https://docs.snyk.io/products/snyk-open-source/language-and-package-manager-support)

[How snyk works](https://docs.snyk.io/snyk-cli/test-for-vulnerabilities/use-snyk-open-source-from-the-cli#how-snyk-works) 

Snyk analyzes only your manifest files. Based on the analysis, Snyk creates a hierarchical tree of the structure represented in the manifest file: both its direct and indirect (transitive) dependencies and the points at which the different packages are introduced. Once the tree has been built, Snyk uses its vulnerability database to find vulnerabilities in any of the packages anywhere in the dependency tree. Using Snyk makes it easier to analyze the project than fixing the project from its source. You can quickly identify the point at which any given vulnerable package was introduced.
When snyk test runs, it tries to autodetect your project type by looking for the following files and analyzing the first of the files that it finds. To analyze multiple manifest files see [Monorepos and projects with multiple manifest files](https://github.com/snyk-cli/test-for-vulnerabilities/use-snyk-open-source-from-the-cli#monorepos-and-projects-with-multiple-manifest-files) on this page. Files that Snyk uses to autodetect the project type include, but are not limited to, the following:

* yarn.lock
* package-lock.json
* package.json
* Gemfile.lock
* pom.xml
* build.gradle
* build.sbt
* Pipfile
* requirements.txt
* Gopkg.lock
* vendor/vendor.json
* obj/project.assets.json
* packages.config
* composer.lock
* build.gradle.kts
* go.mod

### Features

1. To improve control over your tests, you can use the --severity-threshold option for the snyk test command with one of the supported levels: **low|medium|high|critical**. With this option, only vulnerabilities of the specified level or higher are reported.


2. The enterprise version includes following feature:

  > * License compliance
  > * Jira integration
  > * Rich API
  > * Reports
  > * On prem container registries
  > * Security policy management
  > * Enterprise success plan

3. Secure project in long term

  > [Protect your code with patches](https://github.com/snyk-cli/secure-your-projects-in-the-long-term/protect-your-code-with-patches)

  > [Monitor your projects at regular intervals](https://github.com/snyk-cli/secure-your-projects-in-the-long-term/monitor-your-projects-at-regular-intervals)

  > [Separating projects by branch or version](https://github.com/snyk-cli/secure-your-projects-in-the-long-term/grouping-projects-by-branch-or-version)

4. integrate with Jenkins, [how to add snyk to your pipeline](https://plugins.jenkins.io/snyk-security-scanner/)

5. snyk container
<img width="831" alt="Screen Shot 2022-06-06 at 20 44 13" src="https://user-images.githubusercontent.com/23300080/172226015-86c1a42a-583e-4024-b386-2b6df031d7d0.png">

6. integrate with [k8s](https://docs.snyk.io/products/snyk-container/kubernetes-workload-and-image-scanning/kubernetes-integration-overview) 

General idea:
It gives you a detailed report and further solutions of any vulnerability found. It is easy to deploy and covers the security database extensively. it is excellent, scanning the images(new/old) for any potential threat.

The notifications along with useful tips about the vulnerability help developers in understanding the issue and building a suitable fix before also commit to github. 