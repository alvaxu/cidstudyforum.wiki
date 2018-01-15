1. if you don't have an IDE with git plugin, install git for windows [here](http://gitforwindows.org/), and then in the git CMD, clone wiki repository to your local machine:  
   _git clone https://github.com/alvaxu/cidstudyforum.wiki.git_

2. config your github username:  
   _git config --global user.name "Your Name"_  
   _git config --global user.email  you@example.com_

3. pull the latest version to your local machine, please always do this before you push anything:  
   _git pull_
3. go to the repository and copy your images into the [image] folder of the repository - Please **BE CAREFUL** here, use Chinese words as image name would cause issues.  
   _cd cidstudyforum.wiki_  
   _cp C:\Users\zhangtao6\Desktop\WindowsServicesManager.jpg images/_

5. commit and push your new images to server:  
   _git add -A_  
   _git commit -m "your comments"_  
   _git push_

6. if you got an error message [fatal:unable to access|OpenSSL SSL_connect: SSL_ERROR_SYSCALL in connection to github.com 443], please add [env GIT_SSL_NO_VERIFY=true] before your git command, such as:  
   _env GIT_SSL_NO_VERIFY=true git push_

7. instead of above, you can do the similar thing in UI window via your IDE or git GUI.  
