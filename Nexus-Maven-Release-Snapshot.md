## Install Nexus
 * [中文](https://www.linuxidc.com/Linux/2016-08/134617.htm)
 * [English](https://drmanalo.github.io/blog/2017/installing-nexus-centos7.html)
 * test url - wget http://47.94.229.236:8081/nexus/
 * [Configuring Nexus as a Service](https://books.sonatype.com/nexus-book/2.11/reference/install-sect-service.html)

## Maven Release-Snapshot
 * [Maven之setting.xml配置文件详解](http://blog.csdn.net/moshenglv/article/details/52027125)
 * [快照与发布，RELEASE与SNAPSHOT](http://blog.csdn.net/wangb_java/article/details/66000956)
 * [maven scm 配置git](http://blog.csdn.net/u012076316/article/details/52174313)

## Jenkins Config
 * [Maven Release Plug-in Plug-in](http://wiki.jenkins-ci.org/display/JENKINS/M2+Release+Plugin)
 * maven repo - /var/lib/jenkins/.m2/
 * git user name email - Configure System -> Git plugin
 * ERROR FIX: git error ref HEAD is not a symbolic ref

```
Job Config -> git -> Additional Behaviours -> Check out to specific local branch -> Branch name: master
```

## Others
 * [git flow with release]https://bitbucket.org/atlassian/jgit-flow/wiki/Home
