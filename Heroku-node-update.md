# Heroku node update procedure:
[First time update (initial setup needed)](#1---updating-for-the-first-time-using-this-procedure)

[Further updates (setup already performed previously)](#2---updating-after-the-first-time-using-this-procedure)

## 1 - Updating for the first time using this procedure:

* 1 - Before starting the process to update your Cartesi Node on Heroku, you must have git installed on your computer, so you are able to clone the project repository, and also Heroku CLI tools, to update your node. If you are using Linux or macOS it is very likely you already have git installed. You may take a look at the official site for instructions on how to install git for your OS (https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) or some other resource specific to your OS/distribution. To install Heroku CLI tools, please refer to their official documentation (https://devcenter.heroku.com/articles/heroku-cli#download-and-install).

* 2 - Once you made sure to have the required software, it is time to clone the Cartesi Node repository, open a terminal and use the git clone command to do so:
  ```
  $ git clone https://github.com/cartesi/noether.git
  ```

* 3 - After cloning the repository, enter it's directory:
  ```$ cd noether```

* 4- And login on your Heroku account:
  ```$ heroku login```
  A browser page will pop up, enter your Heroku credentials to finish the login process
  
* 5 - Now it is time to add the Heroku app git URL as another remote. In order to do that, the first step is heading to your Heroku Dashboard (https://dashboard.heroku.com/apps), selecting your Cartesi Node app in the list and then select the "Settings" entry on your Cartesi Node app dashboard. Once the app settings are open, copy the git URL available in the "App Information" section, it has the following format: ```https://git.heroku.com/<YOUR_APP_NAME>.git```
After getting your Heroku app git url, you might want to open the app log in the Heroku Dashboard ("More" button -> "Show logs") to follow the moment your node restarts after you update it.

* 6 - Add the Heroku git URL as another remote named "heroku" using the following command, remember to replace the URL with the one you copied from the Heroku app dashboard and make sure you are in the directory of the repository you cloned in the previous steps.
```$ git remote add heroku https://git.heroku.com/<YOUR_APP_NAME>.git```

* 7 - Finally, you are ready to perform the last step. Push the updated version of the Cartesi Node to your Heroku app:
```$ git push heroku master```
You will see a lot of output emitted by Heroku, stating all the performed operations on deploying your updated node. The output should look similar to this:
```
Enumerating objects: 348, done.
Counting objects: 100% (348/348), done.
Delta compression using up to 12 threads
Compressing objects: 100% (101/101), done.
Writing objects: 100% (348/348), 97.23 KiB | 32.41 MiB/s, done.
Total 348 (delta 228), reused 348 (delta 228)
remote: Compressing source files... done.
remote: Building source:
remote: 
remote: -----> Building on the Heroku-20 stack
remote: -----> Node.js app detected
remote:        
remote: -----> Creating runtime environment
remote:        
remote:        NPM_CONFIG_LOGLEVEL=error
remote:        USE_YARN_CACHE=true
remote:        NODE_VERBOSE=false
remote:        NODE_ENV=production
remote:        NODE_MODULES_CACHE=true
remote:        
remote: -----> Installing binaries
remote:        engines.node (package.json):  15.x
remote:        engines.npm (package.json):   unspecified (use default)
remote:        engines.yarn (package.json):  unspecified (use default)
remote:        
remote:        Resolving node version 15.x...
remote:        Downloading and installing node 15.7.0...
remote:        Using default npm version: 7.4.3
remote:        Resolving yarn version 1.22.x...
remote:        Downloading and installing yarn (1.22.10)
remote:        Installed yarn 1.22.10
remote:        
remote: -----> Restoring cache
remote:        Cached directories were not restored due to a change in version of node, npm, yarn or stack
remote:        Module installation may take longer for this build
remote:        
remote: -----> Installing dependencies
remote:        Installing node modules (yarn.lock)
remote:        yarn install v1.22.10
remote:        [1/4] Resolving packages...
remote:        [2/4] Fetching packages...
remote:        info fsevents@2.2.1: The platform "linux" is incompatible with this module.
remote:        info "fsevents@2.2.1" is an optional dependency and failed compatibility check. Excluding it from installation.
remote:        [3/4] Linking dependencies...
remote:        [4/4] Building fresh packages...
remote:        Done in 7.13s.
remote:        
remote: -----> Build
remote:        Running build (yarn)
remote:        yarn run v1.22.10
remote:        $ tsc
remote:        Done in 5.48s.
remote:        
remote: -----> Pruning devDependencies
remote:        yarn install v1.22.10
remote:        [1/4] Resolving packages...
remote:        [2/4] Fetching packages...
remote:        info fsevents@2.2.1: The platform "linux" is incompatible with this module.
remote:        info "fsevents@2.2.1" is an optional dependency and failed compatibility check. Excluding it from installation.
remote:        [3/4] Linking dependencies...
remote:        [4/4] Building fresh packages...
remote:        warning Ignored scripts due to flag.
remote:        Done in 1.02s.
remote:        
remote: -----> Caching build
remote:        - yarn cache
remote:        
remote: -----> Build succeeded!
remote: -----> Discovering process types
remote:        Procfile declares types     -> worker
remote:        Default types for buildpack -> web
remote: 
remote: -----> Compressing...
remote:        Done: 49.8M
remote: -----> Launching...
remote:        Released v10
remote:        https://<YOUR_HEROKU_APP_NAME>.herokuapp.com/ deployed to Heroku
remote: 
remote: Verifying deploy... done.
To https://git.heroku.com/<YOUR_HEROKU_APP_NAME>.git
 * [new branch]      master -> master
``` 

That's it, you are done! You may check your Heroku app log to see that your node restarted after the update was performed.
If you experience any problems during the update process or have any doubts, please let us know so we can give you a hand.

## 2 - Updating after the first time using this procedure:

When updating using this procedure again, only 3 steps are required.

* 1 - Open a terminal and enter the Noether repository directory:
``` $ cd <PATH_TO_NOETHER_REPOSITORY>```

* 2 - Pull the repository updates:
```$ git pull```

* 3 - And finally, push the update to your Heroku app (the command assumes you have setup the Heroku remote as "heroku", like on step 6 of the first-time update procedure) :
```$ git push heroku master```

That's it. You should see an output similar to the one on step 7 of the first-time update using this procedure, and once completed, your node will restart and return to perform it's block mining operation. As always, feel free to clear any doubts or ask for help.