# Brevent-fps-boost-

```cmd package compile -m speed -f <package_name>```

```cmd package bg-dexopt-job```

```cmd activity set-standby-bucket <package_name> active```

```settings put system peak_refresh_rate 120.0```

```settings put system min_refresh_rate 120.0```

```cmd device_config put game_overlay [PACKAGE_NAME] mode=2,fps=120:mode=3,fps=30```

```cmd power set-adaptive-power-saver-enabled false```
