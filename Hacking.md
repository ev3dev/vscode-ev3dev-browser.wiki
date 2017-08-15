For those interested in developing the extension itself, there are a few things you need to know.

* The repository uses [Git Large File Storage][LFS]. If you installed the GitHub desktop client, then this is already installed, otherwise you need to manually install it. Follow the link for details.
* We are currently using the LTS version of [node.js] (6.x). You will need to install this for development.
* After you clone the git repository, run `npm install` to download the node modules.
* Then you can open the folder in VS Code and run using the built-in debug tools.
* If changes are made to `shell.ts`, the `native/*/shell` programs need to be updated using the `build-native.*` scripts. It is unlikely you will need to do this.

[LFS]: https://git-lfs.github.com
[node.js]: https://nodejs.org
