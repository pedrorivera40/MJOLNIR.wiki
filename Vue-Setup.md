# Installing Vue CLI

In order to begin development in Vue, Vue CLI is needed. It is a CLI tool that allows you to scaffold a Vue Project with minimal effort in configuration. 

## Prequisites
Before installing Vue CLI, Node.js and npm must be installed in the development machine. The LTS version is preferred as it is the most stable release. To verify wich is the latest LTS version go to node ***https://nodejs.org/en/***. At the time of writing the latest LTS version is `12.16.1`.
To install Node.js, follow these steps:
1. `sudo apt install curl`
2. `curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -`
3. `sudo apt-get install nodejs`

To verify the installation was successful run the following command:
```
node -v
```
The installed version of Node.js will be printed on screen, for Ex: 
```
v12.16.1
```
Then do the same for npm by running:
```
npm -v
```
The installed version of npm will be printed on screen, for Ex:
```
6.14.1
```
## Ready to install vue
The installation for the Vue CLI is described in https://cli.vuejs.org/. To install perform the following command on the terminal:
```
npm install -g @vue/cli
```

If for some reason, there is an npm permission error while installing vue, do the following:
1. Edit npm configuration for global packages
```nano ~/.bashrc```
2. Once inside the .bashrc file, append the following lines to the bottom of the file:
```
# NPM permissions issue
npm set prefix ~/.npm
PATH="$HOME/.npm/bin:$PATH"
PATH="./node_modules/.bin:$PATH"
```
3. Use ctrl+x , and yes to save and close the file
4. Finally activate the changes by running the following command:
```
source ~/.bashrc
```

## Finally test that all the changes work:
Run the following command:
```
vue --version
``` 
And there should be an output like this `@vue/cli 4.2.3`
