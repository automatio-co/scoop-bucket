# Automatio Scoop bucket

```powershell
scoop bucket add automatio https://github.com/automatio-co/scoop-bucket
scoop install automatio            # the command line tool
scoop install automatio-desktop    # the desktop app
```

- [`automatio`](https://github.com/automatio-co/cli) is the command line tool of [Automatio](https://automatio.ai). Its file in `bucket/` is written by each release of [automatio-co/cli](https://github.com/automatio-co/cli); please open issues there.
- [`automatio-desktop`](https://github.com/automatio-co/automatio-desktop) shows Automatio in a window of its own. It needs an internet connection and an Automatio account. Its files are not signed by a publisher yet; Scoop checks their checksums. Please open issues in [automatio-co/automatio-desktop](https://github.com/automatio-co/automatio-desktop).
