Jenkins is the continuous integration server that is the main brain behind the entire system. Once it is setup correctly with the Project Creator, it is able to monitor projects, build them, run analysis on them, and trigger additional events.

For more information regarding how to use and setup Jenkins, read their documentation at [their Wiki](https://wiki.jenkins-ci.org/display/JENKINS/Home)

This guide will cover the basics of Jenkins and how it is used in the system.

## Job Creation

There is one special job on our server, which is a Jenkins DSL job. What this does is have a DSL script that is used to generate Jenkins job configuration information (which is an XML file). This job relies on many parameters that it needs in order to build jobs. These parameters include things like name, repository links, etc. They are injected into the DSL by the Project Creator and then the job is executed, of which the result of the build is a new job, correctly located in subfolders organized by semester and then project.
The only time that you need to alter this job is if you are changing the Job DSL which is used to create new jobs. For example, if you needed to add more steps to the build process, then this is where you would add it so that all new jobs have the correct configuration. To learn more about this, read about the Jenkins Job DSL plugin [here](https://wiki.jenkins-ci.org/display/JENKINS/Job+DSL+Plugin)

In addition, the current version of the Job DSL script is located here: [Job Creator.dsl](https://github.com/DukeCompSci308/DesignCI/blob/master/JobCreator.dsl) 

## Authentication Configuration 

Jenkins requires users to authenticate themselves before they can access it. This authentication is currently done via GitHub which provides the added advantage of allowing students to access their projects only, and not other projects. 
In order to make this work, you will need to whitelist the name of the organization that hosts the repositories so that users from that organization are automatically recognized by the system. 
To do this, go to Manage Jenkins, then go to [Global Security](http://design.cs.duke.edu/configureSecurity/). Once there, scroll down to the field that is Whitelisted Organizations and enter the new name after the others.

For example, you may want to add duke-compsci308-fall2015 to add the Fall 2015 semester.

Since all authentication is based on GitHub, if you want to make a different user an admin on Jenkins, you will need to add their GitHub username to the ```Admin User Names``` field under the [Global Security](http://design.cs.duke.edu/configureSecurity/) options.

## Organization

The Job builder creates the jobs automatically organized into semesters and then projects. This is done based on the GitHub organization name, so do not change the format of that or else bad things may happen. For example, it will take duke-compsci308-spring2015 and create a Spring 2015 folder in which everything is placed. Then, when a repository is created, it will create a folder for the type of project that is. For example, slogo_team01 will make a Slogo folder, and in that a Team 01 job which is the final job for the repository.
Making changes to the structure of this naming needs to be changed in the [job creator code](https://github.com/DukeCompSci308/DesignCI/blob/master/web/helpers/jenkins.js). 

## Jenkins Steps

The Jenkins build is triggered by changes to the repository, detected by webhooks from GitHub, or via manually building a job. As part of the build process, the job will clone the repository, track the changes that have happened since the last build, and then begin the process of building. The first step is to analyze the code with PMD's Copy Paste Detector to find duplicate code. Once this is done, it attempts to actually compile the code into a jar. This will fail if there are any compilation errors, and that will then cause the entire job to fail. 
**It is VITAL that student's make sure that there projects will build on Jenkins and so they do need to be checking this.** 
Once the project finishes compiling (either successfully, or as a failure), it will set the appropriate status on the GitHub commit or comment on the Pull Request that triggered the build. In addition to this, it will then being the SonarQube analysis. 
The SonarRunner takes a while to process the code, especially as the projects grow in size. This process may have some error messages, but these generally do not cause failure of the build. This is due to some deprecated sections of the plugins such as PMD.

Once this is all done, you are able to see the build info and view the duplicated code report for the project as well as view the SonarQube analysis.