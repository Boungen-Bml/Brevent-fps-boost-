# Brevent-fps-boost-

```cmd package compile -m speed -f <package_name>```

```cmd package bg-dexopt-job```

```cmd activity set-standby-bucket <package_name> active```

```dumpsys deviceidle whitelist +<package_name>```

```cmd power set-adaptive-power-saver-enabled false```

reset

```dumpsys deviceidle whitelist -<package_name>```

```cmd power set-adaptive-power-saver-enabled true```
