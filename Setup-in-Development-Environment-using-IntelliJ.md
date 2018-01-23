* Open IntelliJ IDE. Click on VCS -> Checkout from Version Control -> GitHub
* Enter the Git Repository URL as “https://github.com/icann/uac-crawler.git” and click on “Test” to check connection to this repository using your GitHub account credentials
* Browse the Parent Directory and enter Directory Name for the project
* Now, click on “Clone” and checkout process will begin
* Click “Yes” when prompted to open the IntelliJ project
* Go to File -> Project Structure -> Project Settings. Go to Platform Settings and add Java SDK 1.8. Now, go Project Settings. In Project SDK, choose “Java SDK 1.8”. Click “OK”
* Now, IntelliJ IDE will detect frameworks used in the project and give an option to configure them. Click on “Configure”. Select “Tapestry” and Click “OK”
* Also, we need to add Spring framework to the project so go to File -> Project Structure -> Project Settings -> Facets. Click on “+” symbol and select “Spring” from the list. Choose module as “web-crawler” and click “OK”
* Now, we need to add spring configuration files. So, click on Spring under web-crawler and click on “+” symbol in right pane. Here, we need to create New Application Context. So, specify some Name and choose Parent context as “none”. Select check boxes for all the configuration files under web-crawler module and click “OK”
* Click on Tapestry under web-crawler module. IntelliJ IDE will report some required libraries are missing, so we just need to click on “Fix” and then “Download”. Click “OK”
* Click OK to save all the settings
* Now, go to Maven Projects tool window. Click on “UAC Crawler Root (root)”. Click on Lifecycle and double click on “clean”. After Build Success, again go to Lifecycle and double click on “install”. While install all the required tables will be created in "uac" database
* Run “WebCrawlerApplication” class and it will display homepage in browser
* Enter URL to be crawled, enter the email address on which report should be sent after crawling is completed, enter the captcha and click on Submit. Crawling process will begin and appropriate message will be shown on front end


