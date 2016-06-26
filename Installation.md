#### Dependencies:
To make **Brackets - NodeJS integration** work you'll need nodejs, npm and mocha installed in your system:

- **Windows**: [Nodejs and NPM for Windows](https://nodejs.org/en/download/)
- **Mac OS X**: [Nodejs and NPM for Mac](https://nodejs.org/en/download/package-manager/#osx)
- **GNU/Linux**: [Nodejs and NPM for Debian/Ubuntu](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions)
- **Mocha for all systems**:
   ```
   npm install mocha -g
   ```
- **Gulp for all systems**:
   ```
   npm install gulp -g
   ```

#### Extension installation:
To install latest release of **Brackets - NodeJS integration** use the built-in Brackets Extension Manager which downloads the extension from the [extension registry](https://brackets-registry.aboutweb.com/).

#### Known issues

##### Error: /bin/sh: npm: command not found (on OSX for homebrew users)

- add PATH to npm binary setting: Open brackets-nodejs-integration via main menu "NodeJS-> Settings..." and save under npm binary the global path:  `PATH=$PATH:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin:/opt/X11/bin:/usr/local/git/bin:/usr/local/sbin:/usr/local/bin && npm`. Then reload the Brackets.

or

- manual installation: Open the extension folder (Help -> Show Extension Folder), go to brackets-nodejs-integration folder, open it on the terminal/prompt and run "npm install".

