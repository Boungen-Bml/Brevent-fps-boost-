# Brevent-fps-boost-

```cmd package compile -m speed -f <package_name>```

```cmd package bg-dexopt-job```

```cmd activity set-standby-bucket <package_name> active```

```cmd device_config put game_overlay [PACKAGE_NAME] mode=2,fps=120:mode=3,fps=30```

```cmd power set-adaptive-power-saver-enabled false```

reset

dumpsys deviceidle whitelist -<package_name>

cmd power set-adaptive-power-saver-enabled true
