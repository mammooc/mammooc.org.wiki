# PhantomJS

## General

In order to execute the tests headless with PhantomJS, the gem "Poltergeist" is required. You have to configure the following to start using PhantomJS:

1. Install PhantomJS
2. Set a global Environment variable

## Installing PhantomJS

You need at least PhantomJS 1.8.1.  There are *no other external
dependencies* (you don't need Qt, or a running X server, etc.)

### OS X

* *Homebrew*: `brew install phantomjs`
* *MacPorts*: `sudo port install phantomjs`
* *Manual install*: [Download this](https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.7-macosx.zip)

### Linux

* Download the [32 bit](https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.7-linux-i686.tar.bz2)
or [64 bit](https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.7-linux-x86_64.tar.bz2)
binary.
* Extract the tarball and copy `bin/phantomjs` into your `PATH` (move file it to /bin/)

### Windows
* Download the [precompiled binary](https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.7-windows.zip)
for Windows

### Manual compilation

Do this as a last resort if the binaries don't work for you. It will
take quite a long time as it has to build WebKit.

* Download [the source tarball](https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-1.9.7-source.zip)
* Extract and cd in
* `./build.sh`

(See also the [PhantomJS building
guide](http://phantomjs.org/build.html).)

## Setting the environment variable

### OS X

* Run `launchctl setenv PHANTOM_JS "true"` in your terminal
* _Notice: You need to restart IntelliJ in order to apply this change_

### Linux
* add 'PHANTOM_JS=true' to file etc/enviroment (as sudo)

# Gem Headless for Ubuntu only

_Hint: Does not work on Mac OS. Please start Firefox in the background before running the tests: `open --hide -a /Applications/Firefox.app/Contents/MacOS/firefox`_

_Hint2: The hint does not work on OS X. At the moment, there is no solution for this._


***


Implemented using [Headless Gem](https://github.com/leonid-shevtsov/headless).

You need to install a virtual display server:

`sudo apt-get install xvfb`

The spec_helper.rb is configured to start Selenium tests headless in one of the following cases:
* Environment variable `USER` ist set to `vagrant` (which is the case when you run it from IntelliJ in a vagrant box)
* Environment variable `HEADLESS_TEST`ist set to `true`