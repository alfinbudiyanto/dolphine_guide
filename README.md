# dolphine_guide

## Fedora

## 1. Install the app first
`sudo dnf install dolphin -y`

## 2. Then check available menu files on your system
Use `ls /etc/xdg/menus/`

**Here is important part,**

**if that folder show**
```╭─ wolfei@fedora ~
╰─❯ ls /etc/xdg/menus/
ls: cannot access '/etc/xdg/menus/': No such file or directory
```
well, just install requirement packages

`sudo dnf install redhat-menus plasma-workspace`

once those packages are installed try to list to make sure

`ls /etc/xdg/menus/`

When it is printed like below, it was installed properly

**if print something like this**
```╰─❯ ls -l /etc/xdg/menus/
total 40
-rw-r--r--. 1 root root 3623 Apr  8  2010 applications.menu
drwxr-xr-x. 1 root root    0 Jan 17  2026 applications-merged/
-rw-r--r--. 1 root root  653 Nov  2  2006 documentation.menu
-rw-r--r--. 1 root root 9904 Aug  4 07:00 plasma-applications.menu
-rw-r--r--. 1 root root  731 Sep 25  2009 preferences.menu
drwxr-xr-x. 1 root root    0 Jan 17  2026 preferences-merged/
drwxr-xr-x. 1 root root    0 Jan 17  2026 preferences-post-merged/
-rw-r--r--. 1 root root 1144 Oct  2  2007 server-settings.menu
-rw-r--r--. 1 root root 1370 Nov  2  2006 settings.menu
drwxr-xr-x. 1 root root    0 Jan 17  2026 settings-merged/
-rw-r--r--. 1 root root  920 Oct  3  2003 start-here.menu
-rw-r--r--. 1 root root 1161 Oct  2  2007 system-settings.menu
```

## 3. Rebuild the KDE service cache
`kbuildsycoca6 --noincremental`

<i>**Note**: `--noincremental` is **optional**, just to make sure it rebuild not just added</i>

Congratulation, you are finished installation, dont need to do anything, just try your app.

## Root Cause
The error occurred because the `/etc/xdg/menus/` directory was missing entirely from your system. Without these core XDG menu XML definitions, `kbuildsycoca6` could not locate `applications.menu` to map and index your installed desktop applications.
