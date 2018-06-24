# Windows
These are the setup and contribution instructions for Windows users
## Dependencies

**Git**: Download installer from [https://git-scm.com/](https://git-scm.com/)
Install using whatever settings you would like, as long as you make sure to choose the option that allows git to be accessible from the Windows Command Prompt.

**Node and NPM**: Download installer from [https://nodejs.org/en/download/](https://nodejs.org/en/download/)


## Project Setup

1. Open a Windows Command Prompt wherever you would like to work on translationCore.
2. Run the command `git clone https://github.com/unfoldingWord-dev/translationCore.git`, or you may clone your own fork.
3. Change directories to the repository directory and run the command `npm install` to install all required Nodejs modules.
4. `npm run install-electron-forge`.
5. `npm run load-apps` will check out versioned submodule commit
6. `npm run update-apps` will pull down the latest submodule commit.
7. Compile and run the project by running `npm run start`

# Mac
These are the setup and contribution instructions for Mac OS users
## Dependencies
**Git**: Download and install [X-Code](https://itunes.apple.com/us/app/xcode/id497799835?mt=12)
Or to save time, just the necessary [command line tools](https://developer.apple.com/download/more/)

**Node and NPM**: Download installer from [https://nodejs.org/en/download/](https://nodejs.org/en/download/)


## Project Setup

1. Open a Terminal wherever you would like to work on `translationCore`.
2. Run the command `git clone https://github.com/unfoldingWord-dev/translationCore.git`, or you may clone your own fork.
3. Change directories to the repository directory and run the command `npm install` to install all required Nodejs modules.
4. `npm run install-electron-forge`.
6. `npm run load-apps` will check out versioned submodule commit
7. `npm run update-apps` will pull down the latest submodule commit.
8. Compile and run the project by running `npm start`


## Troubleshooting

Since the above should work, that doesn't mean it always does. 

1. If the command `npm run install-electron-forge` fails, then you may have to first do `npm install electron --unsafe-perm=true`.


# Linux

The following scripts worked on a Linux Mint 18.2 release.  They are the same as specified in the `.travis.yml` file except that they do not have the headless environment variables specified.

    curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.4/install.sh | bash
    npm install node
    git clone git@github.com:unfoldingWord-dev/translationCore.git
    cd translationCore
    npm run install-electron-forge
    npm i -g npm@5.7.1
    npm install
    npm install -g electron-mocha@4.0.0
    npm run load-apps
    npm run update-apps


Then, run `npm test` to see if the tests pass, or run `npm run start` to get the app going.

## Troubleshooting

Since the above should work, that doesn't mean it always does. 

1. If the command `npm run install-electron-forge` fails, then you may have to first do `npm install electron --unsafe-perm=true`.
2. There are many instances where dependencies like electron need to be installed globally to be able to run. You can fix that by running the command `npm install electron -g` if you don't have permissions, you'll need to use sudo on a mac/linux system, `sudo npm install electron -g`.