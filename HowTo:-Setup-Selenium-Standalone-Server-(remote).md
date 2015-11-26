#Why should one want to set up a Selenium Server?
By using a Selenium Server on a remote or virtual machine you avoit start up a browser and run test on your local machine so you can continue working local while test exexution is taking place. More over you easily can integrate test execution into Continuous Integration (CI) with e.g. Jenkins. For more details about Selenium Server go to dedicated SeleniumHQ Github [page[2]](https://github.com/SeleniumHQ/selenium/wiki/Grid2).

#Prerequisites
Virtual Machine (VM) or remote desktop machine (RD) with Java installed (JRE)
`Selenium Server Standalone JAR`[1]
Webdriver for additional browsers (IE, Chrome, etc.) if you want to use more than just Firefox
Python + Robot Framework + Selenium2Library installed on your local machine

#Set Up Steps
Follow exactly this steps to get a Selenium Server up and running:

1. Log on to your VM or RD and download Selenium Server Standalone JAR [here[1]](http://www.seleniumhq.org/download). Place it in a folder where you can quickly find it e.g. `C:\SeleniumServer`
2. Open command line tool of your choice e.g. `CMD` and `CD` into the folder where you placed the JAR and run
   ```shell
   java -jar selenium-server-standalone.jar -role hub
   ```
to start a Selenium hub which will manage our nodes (for details go [here](https://github.com/SeleniumHQ/selenium/wiki/Grid2)). Your should see some output like in picture_1.

picture_1

3. Open another CMD window and `CD` again into the folder where the JAR is located and run
   `java -jar selenium-server-standalone.jar -role node -hub http://localhost:4444/grid/register`
   to start a node which our test will be executed on later. You should see some output like in picture_2.

picture_2

4. That´s it. Selenium Server is up and running.
5. Now let´s check if we have done everything right. In a browser on your local machine goto http://hostname:4444/grid where 'hostname' is the name of your VM or RD. You should see something like in picture3. When you click on link view config you should see something like in picture4.

picture_3
picture_4

#Usage
TODO



[1] http://www.seleniumhq.org/download
[2] https://github.com/SeleniumHQ/selenium/wiki/Grid2


