# Bootlocker

```text
 ____              _   _                 _
| __ )  ___   ___ | |_| |     ___   ___ | | _____ _ __
|  _ \ / _ \ / _ \| __| |    / _ \ / __|| |/ / _ \ '__|
| |_) | (_) | (_) | |_| |___| (_) | (__ |   <  __/ |
|____/ \___/ \___/ \__|_____|\___/ \___||_|\_\___|_|

             M B R   O V E R R I D E
                  
```

**MBR Override bootlocker — Written in Go**
 build instructions open build.bat optional edit text of first screen and mbr screen

 
 edit main.go:

cfg.BootText = readLine(r)

to:

cfg.BootText = "YOUR MBR TEXT HERE"
