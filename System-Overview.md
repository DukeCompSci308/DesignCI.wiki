The system is made up of several different tools:
* [Project Creator](Project-Creator)
  * This is a custom tool that monitors GitHub for repository creation and then creates maven files, Doxygen files, and sets up a job on Jenkins CI.

* [Jenkins CI](Jenkins)
   * This is a continuous integration server that is used to monitor the repositories and build projects when they are changed (code pushed). It also monitors pull requests and provides feedback on them whether they have built or not.

* [SonarQube](SonarQube)
   * This is a code quality analysis tool that is used to monitor the code quality of the student work. It has configurable rules that are used in the analysis of the code and creates issues for each problem found. In addition to this, it is able to measure different metrics, including lines of code, duplicated code, etc.


## System Workflow

In order for the system to work, it needs to know about a particular project. This is done by setting up a webhook in the GitHub Organization settings, which is used to push an event to the Project Creator to indicate when a new repository has been created.

Once this happens, the project creator is able to check out the repository, generate a Maven (pom.xml) file with the correct information, dependencies, etc, and push it back up to the repository. In addition to this, it runs a special job on the Jenkins server which is used to create additional jobs.

Now that the job is created, Jenkins sets up webhooks for GitHub to talk to the server every time an event happens on the particular repository that was created. In this case, the important ones are 'push' and 'pull request'. What these do is send an event to the Jenkins server when an update is made to the repository, and this allows the Jenkins server to begin a build of the project.

Since Jenkins runs a maven job, it will run whatever is specified in the Maven file for that project. In our projects, we run PMD's Copy Paste Detector (CPD) which is used to scan for duplicated code in the codebase. This is due to the SonarQube duplicated code tool not being configurable and so not detecting the level of duplicated code that we want.

If the job builds successfully, then Jenkins will notify SonarQube about it and either create the SonarQube project if it does not exist, or trigger a new analysis of the project so that the code information is up to date. SonarQube takes the source files and runs multiple scans over it to check for problems based on the Rules that are specified. Rules can be updated and changed at any time, and any subsequent analyses will use the update rules.

Once all of this happens correctly, Jenkins will notify Github that the latest commit, or the pull request, are valid and it will either comment on the pull request or provide a check on the branch information indicating that.
