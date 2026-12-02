Forked from: https://github.com/toothbrush/debounce-mac

See [README.orig.md](./README.orig.md) for the upstream README (build,
install, Accessibility permissions).

## My setup

One binary per debounce delay, with a symlink selecting the active one:

```
/usr/local/bin/debounce_50
/usr/local/bin/debounce_100
/usr/local/bin/debounce_125
/usr/local/bin/debounce_150
/usr/local/bin/debounce -> /usr/local/bin/debounce_125
```

- **Build a variant:** set `DEBOUNCE_DELAY` (ms) in `debounce.m`, then
  `make && cp debounce /usr/local/bin/debounce_<ms>`.
- **Auto-start:** copy `com.debounceMac.app.plist` to
  `~/Library/LaunchAgents/` and `launchctl load` it. It runs
  `/usr/local/bin/debounce` as my user (no `sudo`), so `debounce` needs
  Accessibility access.
- **Switch delay:** repoint the symlink and restart the agent:

  ```ShellSession
  $ ln -sf /usr/local/bin/debounce_<ms> /usr/local/bin/debounce
  $ launchctl stop com.debounceMac.app
  $ launchctl start com.debounceMac.app
  ```

- **Logs:** `/usr/local/var/log/debounce.log` (the directory must exist).
  Every suppressed keystroke is logged, and the file is never rotated.
