![Git Logo](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e0/Git-logo.svg/2000px-Git-logo.svg.png)  

# Mac Terminal commands that help
* [Terminal Shortcut for MacOS through automator](https://stackoverflow.com/questions/35954184/is-there-a-keyboard-shortcut-hotkey-to-open-terminal-in-macos)  
* [Mac Terminal Invoke Text Editor](https://stackoverflow.com/questions/9421717/how-do-i-invoke-a-text-editor-from-the-terminal)  

# The Git commands I've been using to make the bash life a little easier
* [Git logging](https://stackoverflow.com/questions/10063407/git-log-output-log-file)    
Generates graph   
> `git log --pretty=format:'%h : %s' --graph > log.log`  
  
&nbsp;&nbsp;&nbsp;Generates no graph  
> `git log --pretty=format:'%h was %an, %ar, message: %s' > log.log`  
* [Clone a specific branch from a remote repo](https://stackoverflow.com/questions/1911109/how-to-clone-a-specific-git-branch)  
Git clone w/ public key setup  
> `git clone -b my-branch git@github.com:user/myproject.git`  
  
&nbsp;&nbsp;&nbsp;Git clone w/o public key setup  
> `git clone -b my-branch https://git@github.com/username/myproject.git`  
* [Public key setup: public computers might need this](https://gist.github.com/TimothyLe/2364d7dbb055ae0349a1dd054222e4df)  
* [Rename a Branch on Remote](https://multiplestates.wordpress.com/2015/02/05/rename-a-local-and-remote-branch-in-git/)  


