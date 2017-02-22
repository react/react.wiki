
For contribution in react, you will need to install git and fork repository

#Install git
1. sudo apt-get install git
2. git config --global user.name "myGitUsername"
3. git config --global user.email "myGitEmailId"

4. Login github.com
5. fork on https://github.com/facebook/react
6. clone your forked repository using in a directory
	$ git clone https://github.com/myGitUsername/react.git
7. Add remote upstream using 
	cd react (react is directory name where git just cloned your repository)
	$ git remote add upstream https://github.com/facebook/react.git

At this point, you have
1. forked facebook/react repository
2. cloned it on your machine
3. added a remote to upstream to pull all new changes from that remote and merge all conflicts



For coding you will need to set up environment in your machine. (I have used Ubuntu 16.04.2 LTS)

To Install nodejs in ubuntu

1. sudo apt-get update && sudo apt-get -y upgrade
2. curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -
3. sudo apt-get install -y nodejs

for babel
1. $ npm install -g babel-cli

for webpack
1. $ npm install webpack --save
2. $ npm install webpack-dev-server --save

for react 
1. $ npm install react --save
2. $ npm install react-dom --save

some more babel plugins
1. $ npm install babel-core
2. $ npm install babel-loader
3. $ npm install babel-preset-react
4. $ npm install babel-preset-es2015
