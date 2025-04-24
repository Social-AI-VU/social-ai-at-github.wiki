By default the robots use the most recent formal version of SIC (i.e. whatever is on the main branch of the social-interaction-cloud). However, say you make some changes to the framework code and you want to test it on a robot before pushing to the main branch. You can easily do this by passing in 'dev_test' and 'test_repo' arguments when you initialize your robot of choice within your application.

With Pepper, for example:

`Pepper(ip, dev_test=True, test_repo="/path/to/your/dev_repo/social-interaction-cloud")`

'dev_test' indicates that you want to bypass using the default version of SIC and use a test version. If this argument is not passed in as true, the robot will automatically make sure it uses the most recent, formal version of SIC. 'test_repo' is the path to where you've stored the social-interaction-cloud Git repository, where you're editing the framework code. In this directory you should be checked out to the branch you want to test on the robot. This directory is zipped up and installed on the robot.

Once you've installed your test version of SIC onto the robot you do not need to keep passing in the 'test_repo' argument unless you make more changes to the framework. In fact, you will want to get rid of the argument, because installing a test version of SIC onto the robot eats up a few minutes every time you run the application. However, you still need to keep the 'dev_test' flag so the robot runs whatever the latest test code was.

I usually have two lines of code per robot in my applications that I will toggle by commenting out as I'm developing:

`Pepper(ip, dev_test=True, test_repo="/path/to/your/dev_repo/social-interaction-cloud")`

`# Pepper(ip, dev_test=True)`

If I make changes to the framework I make sure I uncomment the first line and comment the second so that the new framework code is installed. Once I do that, if I am only making changes to the application, I uncomment the second line and recomment the first.