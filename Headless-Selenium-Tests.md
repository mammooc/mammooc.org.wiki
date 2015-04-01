_Hint: Does not work on Mac OS. Please start Firefox in the background before running the tests: `open --hide -a /Applications/Firefox.app/Contents/MacOS/firefox`_

_Hint2: The hint does not work on OS X. At the moment, there is no solution for this._


***


Implemented using [Headless Gem](https://github.com/leonid-shevtsov/headless).

You need to install a virtual display server:

`sudo apt-get install xvfb`

The spec_helper.rb is configured to start Selenium tests headless in one of the following cases:
* Environment variable `USER` ist set to `vagrant` (which is the case when you run it from IntelliJ in a vagrant box)
* Environment variable `HEADLESS_TEST`ist set to `true`