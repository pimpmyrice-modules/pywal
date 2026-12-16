# pywal pimp-module

[PimpMyRice](https://github.com/daddodev/pimpmyrice) module for programs that read [pywal](https://github.com/dylanaraps/pywal)'s colors.

## Set up

```bash
pimp module install pywal
```

On every theme apply the module writes pywal's files to `~/.cache/wal`, in pywal's formats: `colors`, `colors.json`, `colors.sh`, `colors.css`, `colors.Xresources`, `colors-wal.vim` and `sequences`. Programs that read pywal's colors, such as pywalfox, then follow the active theme. You do not need pywal installed.

To recolor new terminals, add this line to your shell's rc file:

```sh
cat ~/.cache/wal/sequences
```
