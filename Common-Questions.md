# What is a workspace?
A workspace stores all the submissions from a piece of coursework or other assignment given to your students that you would like to check against plagiarism. Once all the submissions have been uploaded, you are then able to run a template which will run a pre-defined set of detectors to find instances of plagiarism between the submissions uploaded.

# Will my submissions be checked for plagiarism against online sources or submissions from previous years?
At the moment Sherlock only checks for plagiarism between submissions in the workspace being analysed.

# How long will analysis take?
It is not possible to answer this question as it depends on a number of factors including: the speed of your computer, the number of submissions in the workspace and the computational requirements of the detector(s) being ran. <br /><br />If there are is a large number of submissions and/or complex detectors are being ran, such as the N-Gram Detector, it is likely to take some time.
<br /><br />
(Some basic benchmarking has been done on the N-grams detector with default settings. The benchmark showed an average run time of 32 minutes and 36 seconds for a run over 30 files which had an average line count of around 240. This was done on a machine with an 8th gen i5 running at 4.07GHz on 6 cores. This run time is not representative of all systems, however it may serve to help ballpark run times on other high end machines)

# Analysis seems to have frozen, what can I do?
Due to the high computational requirements of plagiarism detection it is very likely that analysis will take a long time. Before interrupting Sherlock, please wait an hour to see if there has been any progress. If there has been some process, it is likely that this task will take a long time to complete; if you require results sooner: run Sherlock on a more powerful machine, reduce the number of submissions being analysed or disable the computationally expensive detectors. If there has been no progress, cancel the task in the queue or close Sherlock and try again; if the problem persists, please contact the developers using GitHub [Issues](https://github.com/DCS-Sherlock/Sherlock/issues/).

# I've attempted to run a template, but it says "there are no active detectors". What does this mean?
This means that the template you are running does not have any detectors selected so no analysis will be started. Please update the template or contact the owner of the template (if it is public) to fix the issue.

# I've got another question that is not answered here
If you have another question please visit the GitHub [Wiki](https://github.com/DCS-Sherlock/Sherlock/wiki/) or view the GitHub
[Issues](https://github.com/DCS-Sherlock/Sherlock/issues/). 

# What is a template?
A template stores a list of detectors you want to run and allows you to customise the parameters for each detector. Each template can then be ran on any workspace as long as the workspace and template languages match.

# What happens if I delete a submission?
If you delete a submission all results that involve the submission will no longer be available. Therefore, please ensure that you no longer need the results, or have printed the reports out, before deleting any submissions in a workspace you need the results from.

# Will my results be affected if I modify or delete a template?
No results will be affected if you modify or delete a template. Please note that if you re-run a results set it will not use the updated template parameters.

# How do I register an account?
No accounts are needed if you are running Sherlock locally, you should be logged in automatically. If Sherlock is running on a server, it is not possible to register for an account yourself; you must contact the admin/webmaster to create an account for you.

# I've forgotten my password, how can I reset it?
Please contact the admin/webmaster who will be able to reset your password for you.