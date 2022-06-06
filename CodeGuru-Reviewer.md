How to integrate CodeGuru to CICD pipeline:

The application deployment workflow starts by placing the application code on a GitHub SCM. To automate the scenario, we have added GitHub to the Jenkins project under the “Source Code” section. We chose the GitHub option, which would clone the chosen GitHub repository in the Jenkins local workspace directory. [source](https://aws.amazon.com/blogs/devops/automating-detection-of-security-vulnerabilities-and-bugs-in-ci-cd-pipelines-using-amazon-codeguru-reviewer-cli/)

<img width="808" alt="Screen Shot 2022-06-06 at 22 09 58" src="https://user-images.githubusercontent.com/23300080/172239934-2640186d-ff81-492f-8322-e152f94e5ac1.png">

AWS CodeGuru is actually made up of two separate tools, including a [Reviewer](https://docs.aws.amazon.com/codeguru/latest/reviewer-ug/welcome.html) and a [Profiler](https://docs.aws.amazon.com/codeguru/latest/profiler-ug/welcome.html)

Developers must commit the code they want to review to a hosting repository such as GitHub, Bitbucket Cloud or AWS CodeCommit. CodeGuru Reviewer analyze that code, searching for bugs and offering potential fixes for them. This is all done within the code repository itself, so for example, if the developer is using GitHub, CodeGuru will create a pull request and add a comment with specific information about the bug it has found and any potential fixes it recommends.

It only support Java and Python. it detects resource leak prevention or security analysis, secrets, validates input parameters validation.
it supports:
[AWS CodeCommit](https://docs.aws.amazon.com/codecommit/latest/userguide/welcome.html)

* Bitbucket
* GitHub
* GitHub Enterprise Cloud
* GitHub Enterprise Server
* Amazon S3

It can be accessible via AWS CLI, Amazon Console, SDK. 

There are 3 different ways of review: [source](https://docs.aws.amazon.com/codeguru/latest/reviewer-ug/repository-analysis-vs-pull-request.html)

<img width="1199" alt="Screen Shot 2022-06-06 at 22 33 35" src="https://user-images.githubusercontent.com/23300080/172244045-92b771a1-995d-4000-b82c-b9f04c3c88b2.png">


