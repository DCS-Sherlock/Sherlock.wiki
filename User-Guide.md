# Launching Sherlock
If running locally, please visit the [Running Sherlock Locally](https://github.com/DCS-Sherlock/Sherlock/wiki/Running-Sherlock-Locally) page of the wiki to learn how to launch Sherlock.
Once you launch the JAR file, the following splash screen should appear. 

![Splash](https://i.imgur.com/jIQa1rN.png)

After the embedded web server and Sherlock engine has finished launching, the following window should appear. By clicking `Open Dashboard` your default web browser should open at `http://localhost:2218`. Alternative, you can go directly to http://localhost:2218. Please ensure that the `2218` port is free on your computer and that no other applications are using that port; typically this should not be an issue.

![UI](https://i.imgur.com/PuT7ffi.png)

If running locally, there is no need for accounts so you will be automatically logged in when you visit for the first time:

![Local Login](https://i.imgur.com/scyEltt.png)

Therefore, the navigation bar will look similar to this:

![Nav: Local](https://i.imgur.com/niBLGwC.png)

If Sherlock is running on a server, you need to ask the webmaster/administrator for both the the URL to the server and for them to create an account for you. Therefore, the navigation bar will look similar to this if you are given an admin account:

![Nav: Server](https://i.imgur.com/7ha3ekJ.png)

# Job Templates
Templates store the list of detectors a user might want to run, and allows them to customise the parameters for each detector. Each template can then be ran on any workspace as long as the workspace and template languages match.

Clicking on `templates` on the navigation bar will show you the list of templates currently available. If there are multiple users on the system, other users may set their templates as public. If a template is public, you will be able to view the template details but not update the template itself. If you would like to change a public template, you need to copy the template and then update the copied template.

The following image shows the page for managing a job template. It allows you to change the name, language and select which detectors to run.

![Manage Template](https://i.imgur.com/zL7JCWR.png)

On the right side of the manage job template page is the list of the active detectors (remember to click update if you add or remove a detector). By clicking `manage parameters` you can then edit the parameters for a detector. The image below shows an example of the adjustable parameters for the N-Grams detector (please note the parameters may have changed): 

![Detector Parameters](https://i.imgur.com/zf1ZRHR.png)

# Workspaces and Results

Workspaces store all the submissions from a piece of coursework or other assignment that a user would like to check against plagiarism. Once all the submissions have been uploaded, the user is then able to run a job template which will run the set of detectors to find instances of plagiarism between the submissions uploaded.

The image below shows that the manage workspace page currently looks like:

![Manage Workspace](https://i.imgur.com/PeeuECW.png)

Since Sherlock is running as a website, and not as a local application, it is not possible to access the full path information for files or folders as most browsers have security features preventing JavaScript from knowing the local path. This can make uploading files in multiple folders more difficult, therefore, the user is asked how the submissions are stored locally on their computer and provides different advice on how to upload them based on their answers. For example, if each submission is stored in a single folder, the user is advised to archive all the submissions into a singular zip file before uploading that file. The image below shows the upload submissions page:

![Upload submissions](https://i.imgur.com/PiUFobW.png)

## Results
The results page details the information about the task, including the detectors which ran. If the job is still active, the user is able to track the progress of the job:

![Pending](https://i.imgur.com/zlN1Npa.png)

After the task has finished a graph detailing the distribution of scores from all the submissions is displayed as well as a list of all the submissions with matches between the two:

![List of Submissions](https://i.imgur.com/NNca2c5.png)

Graphing the connections between submissions is an extremely valuable tool for certain users; and the graphing page allows the user to build their graph from scratch. Initially, all the nodes and edges are hidden; this is to prevent the graph from appearing too cluttered. Below the graph is a list of all the submissions, and they can select which submissions they would like to appear.

Each node on the graph is coloured based on the overall score of the submission and the edges between two nodes are coloured based on the relative score between the two.

![Graph](https://i.imgur.com/D92Z20L.png)

### Comparison

The comparison page shows all the files for the first submission on the left, and all the files for the second submission on the right. Lines are highlighted if there is a match between the two submissions:

![Comparison](https://i.imgur.com/VQZPbOH.png)

If you click on a highlighted line, the details of the match are displayed at the bottom of the screen:

![Match Details](https://i.imgur.com/H36mfAi.png)

Additionally, you are able to click `show matches` which displays a list of all the matches.

### Report
The report page displays the overall score for a submission, the matched submissions and an automatically generated executive summary.

![Report Summary](https://i.imgur.com/3NMd0b2.png)

 All the files for the submission are shown on the left, and if you click on a highlighted line the details of the match are displayed on the right:

![Match Details](https://i.imgur.com/S0idjvZ.png)

Both the comparison and report pages are printable, the top of the printed report lists the matches with the reason and location of where the match occurs in the files. After this table, the contents of all the files are included with line numbers to enable the user to find the location of the matches easily.

Please do not attempt to print the comparison or report pages directly without clicking on the `print` button on the top right of the page. This ensures that the page prints out correctly.

# Queued Tasks
Only one task can be ran at a time, by going to the homepage you are able to track the progress of all tasks in the queue:

![Queue](https://i.imgur.com/3f9BxQT.png)

# Account Settings
If Sherlock is running on a server, you are able to change your name, email address and password on the account settings page:

![Account Settings](https://i.imgur.com/hU2ndGt.png)

If Sherlock is running locally, this page will not be accessible.

# Admin Settings
If Sherlock is running on a server, and you are an admin, you are able to access the admin settings page where you can create new accounts and manage existing accounts:

![Admin Settings](https://i.imgur.com/O2uBMn4.png)

The add account page allows you to define the email and role(s) assigned to the user but not the password for the new account.

![Add Account](https://i.imgur.com/YdB4Tc8.png)

After you have created an account, the password is only displayed once to you:

![Added Account](https://i.imgur.com/RUMWkAC.png)

If a user has forgotten their password, you are able to change their password by clicking on the arrow next to `manage` and then `change password`.

# Help Centre

By clicking on help, commonly asked questions will be displayed if you are unsure of anything:

![Help Centre](https://i.imgur.com/ZqzYHHa.png)