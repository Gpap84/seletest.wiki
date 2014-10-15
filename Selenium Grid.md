# _**Selenium Grid setup**_

* Download selenium-server-standalone jar from here: [selenium](http://selenium-release.storage.googleapis.com/index.html?path=2.43/)

* To start a hub:
`java -jar selenium-server-standalone-version.jar -port HubPort -role hub
-nodeTimeout 600`.<br>
When we launch the Selenium Standalone Server in Hub role, it starts listening to nodes and 
Selenium tests on port HubPort. If you browse to http://localhost:HubPort/grid/console
on the Hub machine, it will display the configuration of Hub and the registered nodes:

* Create a bat file with following content in order to register a node:
`java -jar selenium-server-standalone-version.jar -Dwebdriver.chrome.driver=.../chromedriver.exe -role node -hub http://HubIP:HubPort/grid/register -nodeConfig nodeConfig.json`

nodeConfig.json includes information for the node:

![json](https://cloud.githubusercontent.com/assets/3785668/4641723/0ea26a28-543c-11e4-90cd-0f8d8d996e12.png)