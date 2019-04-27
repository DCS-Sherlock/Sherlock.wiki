The following guide will assume you are deploying the application to an [Apache Tomcat](http://tomcat.apache.org/) server.

You can deploy Sherlock to nearly any machine as long as it is running Apache Tomcat. If you are looking for an affordable and easy to use cloud service provider, [DigitalOcean](https://www.digitalocean.com/) is one of the many options available. If you are looking to test without paying, [Microsoft's Azure](https://azure.microsoft.com/) offer a free trial.

If you are unsure of how to install Tomcat onto a server, the following guide may help for installing Tomcat on a Ubuntu server:
[How to install Tomcat 9 on Ubuntu 18.04 by Linuxize](https://linuxize.com/post/how-to-install-tomcat-9-on-ubuntu-18-04/).

Once the Tomcat server has been setup, log into the `Tomcat Web Application Manager` which is typically available at `http://{IP ADDRESS}:8080/manager/html`. From here, undeploy the application with the root `\` path.
![The Tomcat Web Application Manager](https://i.imgur.com/n726nTK.jpg)

Then remove the `ROOT` directory from Tomcat's `webapps` directory using your terminal or FTP manager.

After the default application has been removed, it is time to compile the WAR file. If you have not built Sherlock already, please visit the [Building & Testing Sherlock](https://github.com/DCS-Sherlock/Sherlock/wiki/Building-&-Testing-Sherlock) page.

The WAR file is normally named like this: `Sherlock-x.x.x.war`. The easiest way to deploy the application is to rename the WAR file to `ROOT.war` and then using the `WAR file to deploy` box on the `Tomcat Web Application Manager` to upload and deploy the renamed WAR file.
![The Tomcat Web Application Manager](https://i.imgur.com/DlOcs01.jpg)

The process may take a few minutes, however once it has been completed your application should now be accessible from `http://{IP ADDRESS}:8080`.

If you need to change the port from `8080` to `80` or another one, please [Google it](http://lmgtfy.com/?q=Changing+Port+8080+to+80+using+Tomcat) to find the most up-to-date instructions.