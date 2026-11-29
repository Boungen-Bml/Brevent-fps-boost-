# Brevent-fps-boost-
The optimization command is here, you can copy it. Don't forget to subscribe to my YouTube channel!😊

The following guidelines should be followed during use:

-Find the package name of the app you want to optimize, not the app name itself.

-It should be acknowledged that this method may cause the battery to overheat and drain faster.

-Remove the "<package_name>" part and replace it with the package name of the app.

```cmd package compile -m speed -f <package_name>```

```cmd package bg-dexopt-job```

```cmd activity set-standby-bucket <package_name> active```

```dumpsys deviceidle whitelist +<package_name>```

```cmd power set-adaptive-power-saver-enabled false```



After you've finished playing the game, don't forget to use the reset command below⬇️


```dumpsys deviceidle whitelist -<package_name>```

```cmd power set-adaptive-power-saver-enabled true```

```cmd activity set-standby-bucket <package_name> working_set```



