# Overview

[SonarQube](http://www.sonarqube.org/) is the program that is used to analyze all of the code and generate metrics for the projects. It is highly customizable and configurable and so it is not possible to go through most of what it offers here. For more, detailed information, read their [documentation](http://docs.sonarqube.org/display/SONAR/Documentation)

# User Guide

The SonarQube user guide is available [here](http://docs.sonarqube.org/display/SONAR/User+Guide). Please read this guide to get acquainted with the software properly.
We use this tool pretty much in the way they intended it to be used, and the only real customization has been made in the rules.

# Changing the Home Page Projects

The home page of SonarQube has generally been a list of the projects that are active that semester. Of course, this is something else that will need to be updated every semester. To do this, perform the following steps:
* Create a Filter
  1. Go to [Measures](http://design.cs.duke.edu/sonar/measures/search?qualifiers[]=TRK) in SonarQube
  2. Click on More Criteria and select Key contains
  3. In the text box, type the semester name and the year as one word, for example fall2015 is the key.
  4. Hit Search
  5. Hit Save As and type in a name for the filter, such as Fall 2015.
* Setup the Home Page
  1. Click on Dashboards and then [Manage Dashboards](http://design.cs.duke.edu/sonar/dashboards)
  2. Click on Configure Widgets for the Project List dashboard.
  3. Click on Edit for the Measure Filter as List Widget
  4. Select the new Filter you created in the previous step.
  5. Hit Save

# Troubleshooting
* I get a 503 Service Unavailable page when going to design.duke.edu/sonar
  * This is often because SonarQube has crashed. To start it back up again, SSH into the server and run the following command: ```sudo service sonar start```