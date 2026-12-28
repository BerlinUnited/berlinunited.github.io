# Configuration files

The robot reads its settings from the `.cfg` files in `NaoTHSoccer/Config`. The same setting can appear in several folders, so
that a robot or a competition can differ from the defaults.

## Which file wins

The folders are read in this order. A later folder overrides an earlier one, one setting at a time.

| Order | Folder | What belongs there |
| --- | --- | --- |
| 1 | `general/` | Defaults for all robots and simulators |
| 2 | `platform/<platform>/` | Differences between platforms, such as `Booster-K1`, `Nao6` or `SimSpark` |
| 3 | `competition/<name>/` | Settings for one competition |
| 4 | `scheme/<name>/` | Settings for one place, such as our lab or one field |
| 5 | `strategy/<name>/` | Line-up and team strategy |
| 6 | `robots/<robot>/` | One robot only, such as its camera calibration |

`private/` is read last and kept separate from the public settings.

The files `competition.cfg`, `scheme.cfg` and `strategy.cfg` in `Config` choose the folders for steps 3 to 5. Each contains just
the name of a folder.

## How a file looks

A file contains exactly one group, and the group has the same name as the file. Otherwise the file is rejected with an error. This
is `GameLogger.cfg` of the K1:

```ini
[GameLogger]
gameLogPath = /home/booster/game.log
imageLogPath = /home/booster/images.log
```

Most files belong to the module with the same name. `modules.cfg` switches modules on and off.

!!! tip
    The robot prints every configuration file it loads when it starts. If a setting has no effect, check there first whether a
    later folder overrides it.

!!! gap "Missing content"
    - Which settings to check before a game
    - How to copy a changed configuration to a robot without a full deployment
