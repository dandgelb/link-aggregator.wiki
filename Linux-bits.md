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

`# ~/.profile: executed by the command interpreter for login shells.`
`# This file is not read by bash(1), if ~/.bash_profile or ~/.bash_login`
`# exists.`
`# see /usr/share/doc/bash/examples/startup-files for examples.`
`# the files are located in the bash-doc package.`

`# the default umask is set in /etc/profile; for setting the umask`
`# for ssh logins, install and configure the libpam-umask package.`
`#umask 022`

`# if running bash`
`if [ -n "$BASH_VERSION" ]; then`
    `# include .bashrc if it exists`
    `if [ -f "$HOME/.bashrc" ]; then`
	`. "$HOME/.bashrc"`
    `fi`
`fi`

`# set PATH so it includes user's private bin if it exists`
`if [ -d "$HOME/bin" ] ; then`
    `PATH="$HOME/bin:$PATH"`
`fi`

`case $- in`
  `*i*)`
    `# Interactive session. Try switching to bash.`
    `if [ -z "$BASH" ]; then # do nothing if running under bash already`
      `bash=$(command -v bash)`
      `if [ -x "$bash" ]; then`
        `export SHELL="$bash"`
        `exec "$bash"`
      `fi`
    `fi`
`esac`
