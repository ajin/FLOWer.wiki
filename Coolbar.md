# Running Coolbar
During installation of FLOWer Client, you can select the version of Coolbar needed to be installed. There are two version, java and win32 executable version. 

## Java
Default java based Coolbar will be started by using `sjc coolbar` command. However, to start Coolbar by using `java` command a classpath is required.

```CMD
cd "C:\Program Files (x86)\FLOWerJava35"
java  -cp . nl.wavefront.flower.flcl.coolbar -p4949 -slocalhost
```

This will give you freedom to start only specified component from Coolbar such as Connection monitor
```CMD
cd "C:\Program Files (x86)\FLOWerJava35"
java  -cp . nl.wavefront.flower.flcl.WfdMon -p4949 -slocalhost
```