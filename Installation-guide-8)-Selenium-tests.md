Pull two docker images: 
````md
docker pull selenium/standalone-firefox  
docker pull selenium/standalone-chrome 
```` 
Then launch one of them inside shanoir_ng_network (both of them use port 4444 so stick to one at the time):
````md
docker run --name selenium-firefox --network=shanoir_ng_network --privileged --restart=always -p 4444:4444 -d selenium/standalone-firefox
````
or  
````md
docker run --name selenium-chrome --network=shanoir-ng_shanoir_ng_network --privileged --restart=always -p 4444:4444 -d selenium/standalone-chrome
````
  
You can acces Selenium hub on **http://localhost:4444/wd/hub**  
  
Launch tests:  
* Install Python 2: https://www.python.org/downloads  
* Install selenium: 
````md
pip install selenium
````
* Copy(=pull) python files that are in shanoir-ng-tests/tests    
* If you want to launch tests locally, you will need to download chrome webdriver and/or ie webdriver and copy it to tests repository. Doocker image already has it.  
     - https://sites.google.com/a/chromium.org/chromedriver/downloads  
* Latest versions of Firefox (47+) require Desired Capabilites of marionnette to be true. This is done for docker images, for local testing, check the code for:   
````md
from selenium.webdriver.common.desired_capabilities import DesiredCapabilities  
dc = DesiredCapabilities.FIREFOX   
dc['marionette'] = True  
driver = webdriver.Firefox(desired_capabilities=dc)
````
  
* **Two configurations are possible:**  
   - Remote (in docker, headless) : 
        - with **--remote** flag 
        - **-a** (--address) must be **http://shanoir-ng-nginx**
        - **-b** for browser: firefox or chrome
        - **-u** username
        - **-p** password
        - example: 
        ````md
        python shanoir_ng_users.py --remote -b firefox -a http://shanoir-ng-nginx -u mylogin -p mypassword
        ````
        - check your results in hub (http://localhost:4444/wd/hub)
   - Locally :
        - **-a** (--address) for example **http://localhost**
        - **-b** for browser: firefox, chrome or ie etc
        - **-u** username
        - **-p** password
        - example:
        ````md
        python shanoir_ng_users.py -b firefox -a http://localhost -u mylogin -p mypassword
        ````

Selenium/marionette/firefox bugs:
- https://github.com/mozilla/geckodriver/issues/389