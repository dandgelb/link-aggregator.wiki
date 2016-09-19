### Python packaging
http://python-packaging.readthedocs.org/en/latest/

### Gitlab installation issue with upstart
http://stackoverflow.com/questions/23810498/gitlab-installation-on-debian-wheezy-fails-demanding-initctl

### Unable to connect to upstart while installing gitlab
https://www.nesono.com/node/368

### Gitlab issue stuck
https://gitlab.com/gitlab-org/omnibus-gitlab/issues/191

solves by running

`'sudo /opt/gitlab/embedded/bin/runsvdir-start' `

in another ssh session

https://gitlab.com/gitlab-org/omnibus-gitlab/issues/117

### Find and replace occurrence of string in a directory recursively

`grep -rl 'string 1' dir-path | xargs sed -i 's/string 1/string 2/g'`

http://vasir.net/blog/ubuntu/replace_string_in_multiple_files

### Given two directories find identical files
`diff -srq dir1/ dir2/ | grep identical`

http://stackoverflow.com/questions/10087571/given-two-directory-trees-how-to-find-which-files-are-the-same

### Count all lines recursively in a directory
`find . -name '*.java' | xargs wc -l`

One liner

`( find . -name '*.java' -print0 | xargs -0 cat ) | wc -l`

### Gitlab "remote: GitLab: You don't have permission" issue

https://gitlab.com/gitlab-org/gitlab-recipes/issues/27

### node installation ubuntu 15.10
http://fadawar.logdown.com/posts/306683-how-to-install-nodejs-npm-bower-and-gulp-on-ubuntu-15-10

### Install Oracle JDK 1.7 on Ubuntu 
https://www.digitalocean.com/community/tutorials/how-to-install-java-on-ubuntu-with-apt-get

### Solve jenkins error: 'ECONFLICT Unable to find suitable version for jquery'
http://stackoverflow.com/questions/28469163/econflict-unable-to-find-suitable-version-for-jquery-foundation

### Jenkins restart from web url
[jenkins_url]/safeRestart. – This will restart Jenkins after the current builds have completed.
[jenkins_url]/restart – This will force a restart. Builds will not wait to complete.
http://samuelhaddad.com/2013/05/17/restart-jenkins-from-web-interface/

### bash shell after login
add to ~/.profile

### Server Monitoring tools
https://blog.serverdensity.com/80-linux-monitoring-tools-know/

### Delete remote branch - git
git push origin --delete <branchName>
http://stackoverflow.com/questions/2003505/delete-a-git-branch-both-locally-and-remotely

### Eclipse + Graphviz
https://www2.eecs.berkeley.edu/Pubs/TechRpts/2013/EECS-2013-176.pdf

https://github.com/abstratt/eclipsegraphviz

http://archive.oreilly.com/pub/post/graphviz_why_draw_when_you_can.html

https://img.sauf.ca/pictures/2016-04-11/becb485fb73a72fa6941531e3b92bbac.pdf

https://github.com/jrfonseca/xdot.py

https://github.com/zamzam/PetriNetSim

https://gephi.org/screenshots/

http://blockdiag.com/en/blockdiag/index.html

http://ieeexplore.ieee.org/document/1209234/?reload=true&tp=&arnumber=1209234&url=http:%2F%2Fieeexplore.ieee.org%2Fxpls%2Fabs_all.jsp%3Farnumber%3D1209234

https://github.com/tbielawa/PAD-XMPP/tree/master/Graph

https://github.com/tbielawa/Taboot/tree/master/Graph

