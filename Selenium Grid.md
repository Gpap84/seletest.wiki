# _**Selenium Grid setup**_

* Download selenium-server-standalone jar from here: [selenium](http://selenium-release.storage.googleapis.com/index.html?path=2.43/)

* To start a hub:
`java -jar selenium-server-standalone-version.jar -port HubPort -role hub
-nodeTimeout 600`.<br>
When we launch the Selenium Standalone Server in Hub role, it starts listening to nodes and 
Selenium tests on port HubPort. If you browse to http://localhost:HubPort/grid/console
on the Hub machine, it will display the configuration of Hub and the registered nodes:

* Create a bat file with following content in order to register a node:
`java -jar sele## nium-server-standalone-version.jar -Dwebdriver.chrome.driver=.../chromedriver.exe -role node -hub http://HubIP:HubPort/grid/register -nodeConfig nodeConfig.json`

Here we use a json file with all of the information for the node:

{<br>
"class": "org.openqa.grid.common.RegistrationRequest",<br>
"capabilities": [<br>
 &nbsp;{<br>
 &nbsp;&nbsp;"seleniumProtocol": "WebDriver",<br>
 &nbsp;&nbsp;"browserName": "internet explorer",<br>
 &nbsp;&nbsp;"version": "8",<br>
 &nbsp;&nbsp;"maxInstances": 1,<br>
 &nbsp;&nbsp; "platform" : "WINDOWS"<br>
 }<br>
],<br>
"configuration": {<br>
&nbsp;&nbsp; "port": 8989,<br>
 &nbsp;&nbsp;"register": true,<br>
 &nbsp;&nbsp;"host": "locahost",<br>
 &nbsp;&nbsp;"proxy": "org.openqa.grid.selenium.proxy.<br>
 &nbsp;&nbsp;DefaultRemoteProxy",<br>
&nbsp;&nbsp; "maxSession": 2,<br>
 &nbsp;&nbsp;"hubHost": "localhost",<br>
 &nbsp;&nbsp;"role": "webdriver",<br>
 &nbsp;&nbsp;"registerCycle": 5000,<br>
&nbsp;&nbsp; "hub": "http://localhost:4444/grid/register",<br>
&nbsp;&nbsp; "hubPort": 4444,<br>
&nbsp;&nbsp; "remoteHost": "http://localhost:8989"<br>
&nbsp;}<br>
}<br>

## Maven download and setup selenium grid
Next we will see how we could download selenium standalone and start it in pre-integration-test phase using maven-download-plugin

