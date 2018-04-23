Welcome to the javaFunc wiki!
Along with Git commands to make your life easy.

Good read -
https://sethrobertson.github.io/GitFixUm/fixup.html

******Rename branch******

>git branch -m \<branch-name\>

>git push origin :\<old-branch\> \<new-branch-mentioned-above\>

>git push origin -u \<branch-name\>

******Want to completely throw away all your un-pushed changes -******
>git reset --hard HEAD.	

**Create new branch from remote -**
>git clone xxx.git

>git checkout -b new-branch existing-branch

>git push --set-upstream origin new-branch

****Check commit history****
>git log --stat -2 (2 here limit the result up to last two commits only


****Undo committed or staged changes****
>git reset HEAD~ (last commit)

****Undo pushed changes****
>git revert HEAD (because someone has already your pushed changes, this will create new commit)

****Tagging your branch before merging into master branch****
>git tag -a \<current branch name\> -m 'comments for your reference' 



******For deploying in tomcat -******

>-Dcatalina.base="XXProjectRepo\.metadata\.plugins\org.eclipse.wst.server.core\tmp0" 

>-Dcatalina.home="XXProjectRepo\apache-tomcat-6.0.24" 

>-Dwtp.deploy="XXProjectRepo\.metadata\.plugins\org.eclipse.wst.server.core\tmp0\wtpwebapps" 

>-Djava.endorsed.dirs="XXProjectRepo\apache-tomcat-6.0.24\endorsed" 

>-Dnias.config.file="properties/xxx.properties" 

>-Dlog.dir="X" 

>-Duser.timezeone=UTC

## # System design links -
https://github.com/shashank88/system_design

http://perspectives.mvdirona.com/2008/06/facebook-needle-in-a-haystack-efficient-storage-of-billions-of-photos/