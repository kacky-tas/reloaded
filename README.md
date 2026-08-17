## Repo Overview

```
reloaded/                   root
├─ kr1/                     edition
│  ├─ kr1_XX.XXX.txt        map_time
│  ...
│  ├─ kr75_XX.XXX.txt
│  ...
├─ kr6/
│  ├─ kr376_XX.XXX.txt
│  ...
│  ├─ kr450_XX.XXX.txt
├─ README.md                this file
├─ metadata.txt             authors, times
```

## Input Files

Name  
`kr[map number]_[seconds].[thousandths].txt`

For example:  
`kr169_13.862.txt`

Contents:

```
# Map, Time, Author, Date
0 seed [seed]
0 [inputs]
...
```

For example:

```
# kr169, 13.862, Skycrafter, 2026-08-14
0 seed 29553475
0 accel 1
...
```

## How To Contribute

1. TAS a reloaded map faster than the fastest run here.
2. Make sure input file matches format
3. Submit to the Discord server (linked below) in `#submit-your-tas-reloaded`, make a pull request, or send a message to `uncleenk` or `skycrafter` on Discord.
4. For a pull request:
   - Fork the repo
   - Add your TAS to the correct location
   - Update `metadata.txt`
   - Submit a pull request
