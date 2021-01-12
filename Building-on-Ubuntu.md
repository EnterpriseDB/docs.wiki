# Building Docs for development using Ubuntu

We strongly recommend Ubuntu 20.04 (Focal Fossa) or later; updating Python is annoying. For more details on configuring sources and working with docs, please refer to [the README](https://github.com/EnterpriseDB/docs/blob/develop/README.md)

1. Install Git 
   ```shell
   sudo apt install git
   ```
2. Clone repo
   ```shell
   git clone https://github.com/EnterpriseDB/docs.git ~/git/docs
   ```
3. If running Ubuntu 19 or later, you'll already have a sufficiently new version of Python! If older Ubuntu, get Python 3.6 or higher.
4. Install nvm 
   ```shell
   wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.37.2/install.sh | bash 
   ```
   (see https://github.com/nvm-sh/nvm for details)
5. **Close and reopen terminal**
6. Change CWD to the location where you cloned the docs repo in step #2
    ```shell
    cd ~/git/docs
    ```
7. Use nvm to install the version of NodeJS required by the repo
    ```shell
    nvm install
    ```
8. Use npm to install gatsby and yarn
    ```shell
    npm i -g gatsby-cli
    npm i -g yarn
    ```
10. Use yarn to install required packages
    ```shell
    yarn
    ```
11. Pull down shared icon files
    ```shell
    git submodule update --init
    ```
12. Select sources: you can choose none, or many by typing the ID of the sources separated by commas when prompted. For example, `1d,1l1 to select EPAS and PEM
    ```shell
    yarn config-sources
    ```
13. Pull the sources selected in step #12
    ```shell
    yarn pull-sources
    ```
    (respond with `y` when prompted)
    Re-run this command at any time to build the latest sources. For product docs, run `git pull`
14. Build and run!
    ```shell
    yarn develop
    ```
   
