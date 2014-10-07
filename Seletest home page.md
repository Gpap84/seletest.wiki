# _**Welcome to the Seletest wiki!**_

![](https://cloud.githubusercontent.com/assets/3785668/4505683/f1dc0bfc-4af8-11e4-9339-feaae7e43934.png)

Selenium is an open source tool for automating user interaction with various browsers. This project is targeting to create a simple way of writing test scripts running in a local environment or against a remote machine using Selenium Grid server. 


Topics:<br>
1. [Configuration of development environment](https://github.com/GiannisPapadakis/Seletest/wiki/Seletest-home-page#configuration-of-a-development-environment)<br>
2. [Create Spring MVC project](https://github.com/GiannisPapadakis/Seletest/wiki/Seletest-home-page#create-a-simple-spring-project-from-sts-tool)<br>
3. [Project configuration](https://github.com/GiannisPapadakis/Seletest/wiki/Seletest-home-page#project-configuration)<br>
4. [TestNG xml template](https://github.com/GiannisPapadakis/Seletest/wiki/Seletest-home-page#testng-xml-configuration)<br>
5. [TestNG listeners](https://github.com/GiannisPapadakis/Seletest/wiki/Seletest-home-page#listeners-section)<br>
6. [Page Object pattern](https://github.com/GiannisPapadakis/Seletest/wiki/Seletest-home-page#page-objects-design-step-by-step)<br>



## **Configuration of a development environment**

In order to create your test infastructure in your environment you must follow some steps.

* Download apache maven as project management tool ([Maven download page](http://maven.apache.org/download.cgi))
For changing the local maven repo (folder where all the dependencies are going to be stored) locate settings.xml under ApacheMavenDownload\apache-maven-version\conf\settings.xml and change localRepository.../localRepository with the local path that you want to download all the jar libraries.<br>
* Download your favorite IDE (Eclipse or STS). If you download STS apache maven will be downloaded also [https://spring.io/tools/sts/all](STS download site)<br>
* For TestNG to run from your IDE you need to download the testng plugin and install ot to STS as described here.<br>
Go to Help --> Install New Software --> Press "Add..."
<br>
![Download TestNG eclipse plugin](https://cloud.githubusercontent.com/assets/3785668/4496588/1064010c-4a67-11e4-9be4-0fcddd7b483c.png)<br>

In order to see the output of ReportNG library (Results of tests) you must configure the path as shown in the following screen. Go to Window-->Preferences-->TestNG and configure output directory.<br>

![TestNG directory for reports](https://cloud.githubusercontent.com/assets/3785668/4496635/e12e1098-4a67-11e4-9580-e2c9cea240e2.png)<br><br>

* For maven you need to point to the settings.xml from IDE navigating to Window --> Preferences --> Maven --> User Settings. There you can browse to the settings.xml file.<br>
![Maven settings.xml](https://cloud.githubusercontent.com/assets/3785668/4496841/bfa8c632-4a69-11e4-910b-f16d8a4a4844.png)<br>

* Download [Java JDK version 1.7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html) if not already installed.<br>
In order to compile your project in IDE you need also to configure IDE to use the version of JDK you installed.<br>


Open IDE navigate to Window --> Preferences --> Java --> Installed JREs and press "Add...". There browse to the JRE home of your downloaded JDK.<br>


![Install JDK to IDE](https://cloud.githubusercontent.com/assets/3785668/4505370/5ee731d2-4af3-11e4-9267-97df446c6d09.png)<br>


### Create a simple spring project from STS tool

* Register IDE with project lombok:<br>

  Navigate to local maven repository and to path org\projectlombok\lombok\1.14.0. Double click the jat and in the new window install STS.exe tool to lombok.![Lombok](https://cloud.githubusercontent.com/assets/3785668/4511570/58613f18-4b36-11e4-9e00-204a60bc4aab.png)

* In order to proceed we need to create the structure of the test project. Navigate to File --> New --> Other --> Spring --> Spring Project. In the new window provide the name of the project and select Simple Spring Maven template. With this template source folders src/main/java, src/test/java and src/main/resources will be created.
![Spring Project](https://cloud.githubusercontent.com/assets/3785668/4505570/45d89678-4af7-11e4-86b9-3a43a51e53b7.png)<br><br>

## Project configuration 

a] pom.xml setup:

* Repository and artifact for downloading Seletest jar:<br>

![repo](https://cloud.githubusercontent.com/assets/3785668/4512733/cb9308ba-4b43-11e4-8101-905376c28c6e.png)<br><br>
![seletest](https://cloud.githubusercontent.com/assets/3785668/4512750/02aa9048-4b44-11e4-9444-98ba48f35769.png)

* Slf4j and logback-classic in order to print logs to console:

![](https://cloud.githubusercontent.com/assets/3785668/4512523/828326de-4b41-11e4-97e8-defbc0366401.png)


b] Resources:

Under src/test/resources we need to create a basic structure for storing configuration properties for test execution.<br>
![reources](https://cloud.githubusercontent.com/assets/3785668/4515030/bc7a334e-4ba2-11e4-9a37-92cc86272ca6.png)

In demoTest.properties we can store all the variables we want to driver our tests (We can use csv instead if we want)<br>

## TestNG xml configuration

The folder XMLSuites contains the xml files with all the tests we want to run. So now we will present the parameters and their purpose:<br>

![suitexml](https://cloud.githubusercontent.com/assets/3785668/4515043/e58321aa-4ba3-11e4-9ef1-1cd19d148b9e.png)<br><br><br>

* **parameter name="hostURL"**: Is the target host url of the web app under test. It can be defined on \<suite\> tag level - \<test\> tag level or even \<class\> tag level.

* **parameter name="gridHost"**: Is the Url of the selenium grid server if we want to run against one grid server.

* **parameter name="gridPort"**: Is the port of selenium grid server.

* **parameter name="profileDriver"**: Is the custom profile that defines the type of Driver to use. Here we have possible values in the table below:

![profiledriver](https://cloud.githubusercontent.com/assets/3785668/4515075/6e5a1572-4ba6-11e4-9bd4-42b533be0ffa.png)

* **parameter name="browserType"**: Is the browser type for tests run against selenium grid which can take values:<br>
**"chrome","firefox","ie","phantomJs"**

* **parameter name="APILogs"**: Is the parameter that defines if we want to have extra logs in our reports for Page Objects-Page Facades execution

* **parameter name="JVMLogs"**: Is the parameter that defines if we want to have logs for JVM memory usage during test execution. It is very useful for monitoring JVM.

In order to run an xml file from STS you need to specify VM arguments as follow:
Right-Click to xml and press Run as... In the window got Arguments tab and in VM arguments use: 
`-javaagent:${settings.localRepository}/org/springframework/spring-agent/2.5.6/spring-agent-2.5.6.jar`
`-noverify `

![](https://cloud.githubusercontent.com/assets/3785668/4542313/66ef2288-4e20-11e4-92e1-8fec1970400d.png)

### Listeners section

If we run testNG xml from IDE and not from a project management tool such as Maven (we will see later how to run tests with maven) we must define also listener classes:

**org.uncommons.reportng.HTMLReporter**: Custom HTML reports with logs of the tests<br>
**com.automation.seletest.core.listeners.TestListener**: Class contains function for controling test execution (Before-After execution of Test or Configuration methods)<br>
**com.automation.seletest.core.listeners.AnnotationTransformer**: We use this listener to read data from properties or csv files and store them to Map that drives the test input. Also we have custom RetryAnalyzer that retries test execution under conditions.<br>

**Of course you can play around and build your own listener but remember to add it to the xml before run to take effect.....**

## Page Objects Design step by step

In this section we will create abstract layer to test scripts to achieve maintanability. There are two specific patterns that will give us the ability to achieve this **Page Object Pattern** and for conclusion using **Page Facade Pattern** will create business logic to our project.

1. Page Objects

They are stored under src/main/java. This classes extends an Abstract class that can give us the ability to get all the interfaces available. 

**Abstract Page**

Returns objects using factory pattern for choosing Controller(WebDriver-WebDriverBacked) and ActionsBuilder interfaces. 

`public MainController webControl() {`<br>
        `return factoryStrategy.getControllerStrategy(SessionContext.getSession().getControllerStrategy());`<br>
    `}`

` public ActionsBuilderController actionsControl() {`<br>
        `return factoryStrategy.getActionsStrategy(SessionContext.getSession().getActionsStrategy());`<br>
 `}`<br>

**Page Object**

Here we will create a page object for example GitHubPage:

First we store any of the elements we want to interact with in enum class. 

`public enum GitHubPageLocators {`<br>
        `BTN_SIGN_IN(jquery=a:contains(Sign in)){`<br>
           `@Override`<br>
            `public String log() {`<br>
              `return Button Sign in used with locator BTN_SIGN_IN.get();`<br>
            `}`<br>
        `},`<br>
        `BTN_SEARCH(name=q) {`<br>
            `@Override`<br>
            `public String log() {`<br>
               `return Button Search used with locator BTN_SEARCH.get();`<br>
           `}`<br>
        `},`<br>
        `;`<br>

  ` private final String myLocator;`

   `GitHubPageLocators(String locator) {`
        `myLocator = locator;`
    `}`

    public String get() {
        return myLocator;
    }

    //Get a locator from enum with parameters
    public String getWithParam(Object... parameters) {
        return MessageFormat.format(myLocator, parameters);
    }

    // Abstract method which need to be implemented
    public abstract String log();
}


We can implement abstract log method for any locator in order to print a description of locators (more readable) whenever we run the test that uses the specific Object.

Writing the Locator strategy have in mind that the first element should be the parent element of the PO...We can use the parent to focus and find any child elements with the other locators.

Writing functions in PO in order to avoid huge POs we need to summarize actions in PO (UI). For example i need to search in GitHub for a project:

` /**`<br>
     `* Performs a search`<br>
     `* @return GitHubPage `<br>
     `*/`<br>
    `public GitHubPage searchRepository(String search) {`<br>
        `webControl().type(GitHubPageLocators.BTN_SEARCH.get(),search);`<br>
        `actionsControl().press(KeyInfo.ENTER).performActions();`<br>
        `return this;`<br>
`}`<br>

For this scenario in PO we are first typing name of project to search and we are performing a key "Enter" release using Actions builder.

It is critical to have an abstraction that will limit the effort for maintainance after a new feature is added in app. So try to combine actions for method implementation in PO. For interacting with multiple POs we will see the **Page Facade** pattern later on. 

Every PO is annotated with @Component. Such classes are considered as candidates for auto-detection
when using annotation-based configuration and classpath scanning with Spring.

In order Spring to instantiate a bean for the PO we need to create META-INF/spring/test-beans.xml under src/test/resources with the following content:

`<?xml version="1.0" encoding="UTF-8"?>`<br>
`<beans xmlns="http://www.springframework.org/schema/beans"`<br>
 `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:aop="http://www.springframework.org/schema/aop"`<br>
 `xmlns:lang="http://www.springframework.org/schema/lang"<br> xmlns:context="http://www.springframework.org/schema/context"`<br>
 `xsi:schemaLocation="`<br>
`http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-4.0.xsd`<br>
`http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-4.0.xsd`<br>
`http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.0.xsd">`<br>
 
 `<context:annotation-config />`<br>
 `<aop:aspectj-autoproxy />`<br>

 `<!-- Use @Component for page objects -->`<br>
 `<context:component-scan base-package="**com.automation.seletest.pagecomponents.PageObjects**.*"/>`<br>

`</beans>`
***

Now let us write our first test:

Create a class under src/test/java named GitHubSearch with configuration as follows:

* `@DataSource(filePath="./target/test-classes/DataSources/demoTest.properties")`: Test Input Data
* Extend BaseClass: _**SeletestWebTestBase**_  specifying the initialization phase.
* Autowire Page Object:<br>
`@Autowired`<br>
`GitHubPage gitHub;`<br>
* `@SeleniumTest(assertion=AssertionType.HARD, driver=DriverType.WEBDRIVER)`
`AssertionType.HARD`:Verification methods throw AssertionError
`AssertionType.SOFT`:Verification methods throw AssertionError after invocation of @Test
* **Action**:<br>
`gitHub.searchRepository(map.get("gitHubsearch"));` 
The property "gitHubsearch" must be stored inside demoTest.properties.
* **Verification**<br>
`SessionControl.verifyController().elementPresent(GitHubSearchPageLocators.TXT_RESULT_HEADER.getWithParams(map.get("gitHubExpectedResult"))).get();` where we have to get the asynchronous result in order the main thread to wait the result from Spring Task Executor...(Be careful if we do not get the AsyncResult then the test will pass even if the result of the assertion is failed).

_**Complete Example**_

`@DataSource(filePath="./target/test-classes/DataSources/demoTest.properties")`<br>
`@SeleniumTest`<br>
`public class GitHubSearch extends SeletestWebTestBase{`<br>
    `@Autowired`
    `GitHubPage gitHub;`

    `@SeleniumTest(assertion=AssertionType.HARD, driver=DriverType.WEBDRIVER)`
    `@Test`
    `public void gitHubSearch(Map<String, String> map) throws InterruptedException, ExecutionException{`
        `gitHub.openPage().searchRepository(map.get("gitHubsearch"));`
        `SessionControl.verifyController().elementPresent(GitHubSearchPageLocators.TXT_RESULT_HEADER.getWithParams(map.get("gitHubExpectedResult"))).get();`
    `}`

`}`