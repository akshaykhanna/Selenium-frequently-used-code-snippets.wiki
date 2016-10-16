> Repository contains frequently used code spinets for carrying out **web browser automation** using either Java or C# .

# Code Snippets :-

## For Java
* Create a **WebDriver** (chromeDriver) Object
* Set property/location of **chromedriver.exe** (required if you are using selenium on google chrome, else for firefox there is no need)
* Open a specific URL/webpage
* Handle **drop-down** (find drop-down  by id & then select value in it)
* Methods:-
 1. Login to website 
 2. Open multiple webpages (for opening multiple orders in this case) with different instance of browser (i.e. with multiple objects of Webdriver)
 3. Open multiple webpages in **multiple tabs** and in same instance of browser (i.e. with single WebDriver object).
 4. Take & save **screenshot ** (both upper & lower part of webpage) of multiple webpages.

_Selenium-server-standalone-2.53.0.jar_ is jar file required for using selenium & _chromedriver.exe_ is required if you are writing code for chrome browser.

## For C-Sharp
* Import/Using namespaces required.
* Create **IWebDriver **Object for **firefox **browser.
* Methods:-
 1. Login to website
 2. Go to specific webpage/URL
 3. Automate switching b/w multiple pages/url/port/servers after a interval of time in succession and simultaneously carrying out specific task on each page.

_WebDriver.dll_ library is required for selenium in C-Sharp.







