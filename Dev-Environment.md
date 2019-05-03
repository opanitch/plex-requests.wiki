The most important part of this project - other than the code itself - is the environment used to construct the code.  Everyone has their own IDE they like to use (VS Code for me), but when it comes to the Development Environment, we all have to use the same thing.  I'm predominantly talking about Node and NPM here.  As a professional developer, I understand that every project we work on will have different requirements and not every project is going to use the same versions of these backbone tools.  In comes NVM to manage our versions.  Follow the instructions included below

**Windows**<br />
* https://github.com/coreybutler/nvm-windows<br />
**Unix / MacOS**<br />
* https://github.com/nvm-sh/nvm#installation-and-update

Then do the following:<br />
* Navigate to the project folder
* Run `nvm use`
* if the version is not installed, run `nvm install 10.15.3`
* Then run `nvm use` again.

**Note:**<br />
It is possible that you may have to run `nvm use` twice.  If you see an error about a local environment var causing config issues, just run the command again and it will work.