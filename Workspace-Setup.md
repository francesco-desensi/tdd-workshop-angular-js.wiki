# Overview
This page will provide instructions on how to setup your environment for participation in the workshop.

# Pre-requisites
* Your favorite IDE (The instructors will be using IntelliJ/Webstorm)
* Administrator rights on your computer

# Setup

## Dependencies

### GIT

Install git if it is not already installed. Instructions can be found [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

If developing behind a proxy you will need to configure your proxy. This can be done with the following command:

`git config --global http.proxy http://proxy.company.com:88`

### Node.JS

Install Node.JS on your computer if is not already installed. Please use the current LTS build. For Windows it can be downloaded from [NodeJS.org](https://nodejs.org/en/#download). However on OS X and Linux, I would recommend using [NVM](https://github.com/creationix/nvm) to install node.

If you do chose to install node via NVM, and you are behind a proxy, make sure you export the following environment variables:

```
export http_proxy="http://$your_proxy:$port"
export https_proxy="http://$your_proxy:$port"
export HTTP_PROXY="http://$your_proxy:$port"
export HTTPS_PROXY="http://$your_proxy:$port"
```

Also, after installing node, if you are behind a proxy you will also need to configure node to work with it. You can run the following commands to do so:

```
npm config set proxy http://proxy.company.com:88
npm config set https-proxy http://proxy.company.com:88
```

## Getting the source code

To clone a copy of the workshop repository run the following command in the directory you would like to place your workspace:

```
git clone https://github.com/francesco-desensi/tdd-workshop-angular-js.git
```

## Downloading and Installing Dependencies
_Note: If you are on OS X you must install XCode prior to running these steps._


To download and install the dependencies needed to work with the project first install all of the node dependencies by running the command `npm install`.

Then you can install all of the front-end dependencies by first installing bower by running `npm install -g bower` and then running `bower install`. 

## Gulp

The application uses gulp as a task runner so you will need to install its CLI globally as well. You can do this with `npm install -g gulp-cli`.

# Running the application

Run the application with the following command..

```
gulp serve
```

Any changes you make to the UI will be automatically reloaded, however changes to the services will not be. If you need to make a change to the services you will not stop and then run gulp serve again.

# Testing the Application

You can run the UI unit tests by running

```
gulp test
```

You can run the unit tests for the services by running the following:

```
gulp test-server
```

# Debugging

## Unable to install node dependencies

If you are seeing errors such as the one below after running npm install...

```
Error making request.
Error: unable to get local issuer certificate
    at Error (native)
    at TLSSocket.<anonymous> (_tls_wrap.js:1017:38)
    at emitNone (events.js:67:13)
    at TLSSocket.emit (events.js:166:7)
    at TLSSocket._init.ssl.onclienthello.ssl.oncertcb.TLSSocket._finishInit (_tls_wrap.js:582:8)
    at TLSWrap.ssl.onclienthello.ssl.oncertcb.ssl.onnewsession.ssl.onhandshakedone (_tls_wrap.js:424:38)
```

You may need to disable strict ssl for NPM. This seems to be related to issues with certain proxies. This can be done by running `npm set strict-ssl false`

## Unable to install bower due to EACESS error

If you get an error such as this after running `npm install -g bower`

```
npm ERR! Darwin 14.5.0
npm ERR! argv "/usr/local/bin/node" "/usr/local/bin/npm" "install" "-g" "bower"
npm ERR! node v4.4.7
npm ERR! npm  v2.15.8
npm ERR! path /usr/local/lib/node_modules/bower
npm ERR! code EACCES
npm ERR! errno -13
npm ERR! syscall rmdir
npm ERR! Error: EACCES: permission denied, rmdir '/usr/local/lib/node_modules/bower'
npm ERR!     at Error (native)
npm ERR!  { [Error: EACCES: permission denied, rmdir '/usr/local/lib/node_modules/bower']
npm ERR!   errno: -13,
npm ERR!   code: 'EACCES',
npm ERR!   syscall: 'rmdir',
npm ERR!   path: '/usr/local/lib/node_modules/bower'
```

It likely means that you did not have permissions to write to the directory specified in the path property of the error response. This may not be the best solution, but you can try running `sudo npm install -g bower` and see if that resolves the issue. If this still does not work, you can provide your user with permissions to the directory node is trying to write to, in this case "/usr/local/lib/node_modules/". You can do this by running `sudo chown -R $(whoami) /usr/local/lib/node_modules/`. Please note that changing permissions may have consequences so be careful when doing this.

## Unable to run bower install due to EACCES error.

Please see notes above regarding running the chown command. Note that you should not run bower using sudo and it will complain about it if you try.

## Unable to run bower install due to ECMDERR on OS X

If you see this error

```
ECMDERR Failed to execute "git ls-remote --tags --heads https://github.com/yuanqing/malarkey.git", exit code of #69   Agreeing to the Xcode/iOS license requires admin privileges, please re-run as root via sudo.
```

You likely did you accept the XCode license agreement. You can do this by running the command `sudo xcodebuild -license`.