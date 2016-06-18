run the test:

```
$ mvn clean test
```

To generate reports:

```
$ mvn site
```
if successful, Terminal will show:

```
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: xx:xx min
[INFO] Finished at: 201x-xx-xxTxx:xx:xx xx:xx
[INFO] Final Memory: xxM/xxM
[INFO] ------------------------------------------------------------------------
```
Open:

{PROJECT DIR}/target/site/allure-maven-plugin.html
![AllureTestReport.png](https://dl.dropboxusercontent.com/u/104935697/AllureTestReport.png)
![OpenInBrowser](https://dl.dropboxusercontent.com/u/104935697/AllureTestReportIntelliJOpenInBrowser.png)

* An Allure report can be generated for any **JUnit 4** test.