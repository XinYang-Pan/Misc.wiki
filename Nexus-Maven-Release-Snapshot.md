## Install Nexus
 * [中文](https://www.linuxidc.com/Linux/2016-08/134617.htm)
 * [English](https://drmanalo.github.io/blog/2017/installing-nexus-centos7.html)
 * test url - wget http://47.94.229.236:8081/nexus/
 * [Configuring Nexus as a Service](https://books.sonatype.com/nexus-book/2.11/reference/install-sect-service.html)

## Maven Release-Snapshot
 * [Maven之setting.xml配置文件详解](http://blog.csdn.net/moshenglv/article/details/52027125)
 * [快照与发布，RELEASE与SNAPSHOT](http://blog.csdn.net/wangb_java/article/details/66000956)
 * [maven scm 配置git](http://blog.csdn.net/u012076316/article/details/52174313)
 * [maven配置多仓库镜像](https://blog.csdn.net/haohaizijhz/article/details/72841489)


## Jenkins Config
 * [Maven Release Plug-in Plug-in](http://wiki.jenkins-ci.org/display/JENKINS/M2+Release+Plugin)
 * maven repo - /var/lib/jenkins/.m2/
 * git user name email - Configure System -> Git plugin
 * ERROR FIX: git error ref HEAD is not a symbolic ref - https://www.jeejava.com/jenkins-detecting-the-current-branch-failed-fatal-ref-head-is-not-a-symbolic-ref/

```
Job Config -> git -> Additional Behaviours -> Check out to specific local branch -> Branch name: master
```
 * su -s /bin/bash - jenkins
 * ssh key to github (cmd git first to add github rsa to .ssh/known_hosts file)


## Others
 * [git flow with release](https://bitbucket.org/atlassian/jgit-flow/wiki/Home)
 * [How to Release to Maven Central, in One Click](https://www.yegor256.com/2014/08/19/how-to-release-to-maven-central.html)

### maven release and git flow mix use

 * maven release prepare and perform on master, then merge master to develop.
 * git flow 0.1.0
 * maven release tag v0.1.0

step by step

 1. git flow init. develop br
 1. some commits
 1. start release. release br
 1. commits during testing
 1. finish release. tag [0.1.0], develop br
 1. checkout master. master br
 1. mvn prepare. push master, tag [v0.1.0], master br
 1. mvn perform. release to nexus, master br
 1. checkout develop. develop br
 1. merge master. develop br
 1. git push. develop br

## Open Issues
 1. gpg passphrase encoding or using default file
 1. seems like there were 2 uploads in wechat4j project