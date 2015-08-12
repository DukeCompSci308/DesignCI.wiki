# Overview

[SonarQube](http://www.sonarqube.org/) is the program that is used to analyze all of the code and generate metrics for the projects. It is highly customizable and configurable and so it is not possible to go through most of what it offers here. For more, detailed information, read their [documentation](http://docs.sonarqube.org/display/SONAR/Documentation)

# Troubleshooting
* I get a 503 Service Unavailable page when going to design.duke.edu/sonar
  * This is often because SonarQube has crashed. To start it back up again, SSH into the server and run the following command: ```sudo service sonar start```