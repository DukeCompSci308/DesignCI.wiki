Project Creator is a server that runs on the main server. It is a program written in Node.js that makes use of several libraries that allow it to manage the creation process of new projects. In addition to these libraries, it makes use of some custom-written libraries that encapsulate information and make the connection process easier.

This sever needs to be running at all times so that new repositories on GitHub will automatically create Jenkins jobs, and thus run SonarQube analyses. The program should run as a monitored daemon such that if there is a problem with the server and it crashes, it will just start up again. 

## Setup Webhook
There is one item that needs to be configured in order to make the entire system work, and that is setting up a Webhook on the organization that is hosting the repositories. Since the organization changes every semester (why is there not a hierarchical organizational structure in GitHub :( ), this needs to be done every semester after the organization is created. Make sure that you never create any repositories before setting up the webhook as this will require you to manually set up the projects which is an arduous task (and hence why I automated it).

To set up the webhook, perform the following steps:
1. Go to the settings page of the organization. [example (Spring 2015)](https://github.com/organizations/duke-compsci308-spring2015/settings/hooks)
2. Create a new webhook, and enter this URL as the Payload URL: `http://cs308.colab.duke.edu:3000/github/webhook`. Select the `Send me everything` option to send all events, and then hit save. When you hit save it should send a test event to the server. If that worked, then all should be good. If not, check under troubleshooting information. 

In case the Project Creator does not work properly, you can manually start or restart it. To do this, SSH into the server (design.cs.duke.edu). Once in, run the following command to check on the status of the program: ```sudo status designci-github```. If things look ok, you may want to try restarting the service by running ```sudo restart designci-github```. If the program was not running, run ```sudo start designci-github```.

#Troubleshooting
* I created a new repository, but there is no project created on Jenkins.
 * Check to ensure that you have set up the webhook on the organization that you are creating the repository under. This needs to be set up correctly and it also needs to be have the 'repository created' event selected so that GitHub will notify the server when a new repository is created.
    * If the webhook is setup correctly, check and see if there have been any failures reported by GitHub itself regarding the webhook. If it has an X, it is possible that the server is not running. Try start the server and try again.
    * If the webhook is setup and GitHub thinks it is all fine, then check on the Design server to see the logs for the Project Creator. To do this, find out which process it is running as using forever. Run 'forever list' and see if there is a process running there. The run 'forever logs <id>' which will dump the output of the program so that you can see if there were any issues with it`
       * If there were errors reported, you will need to contact  Jonno Schmidt (jonno@schmidtfam.us) and report the problem.
       * If not, then ensure that Jenkins is running correctly, and check to see if there is a pom.xml file in the root of the repository.
* I created a new repository, and it created a job, but it is not building correctly. 
 * It is possible that the webhook was not set up by Jenkins. To do this, you may have to enter it manually.

## Viewing Logs

If something goes wrong, the logs are the best place to find out what happened.
To do this, SSH into the server and run the following commands: ```sudo forever logs```. This will list the programs that are running as well as their log files.
You can either view the log files directly by opening the file or running ```sudo forever logs [index]``` where index is the number on the left of the program.
```designci-github``` is the most important program running, whereas ```designci-website``` is the project metrics website.

