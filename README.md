# CommandScheduler

Config-driven command runner for Paper 1.21.11.

## Features
- Run commands on many player events (join, quit, death, first-join, respawn, world-change, level-change, gamemode-change, teleport, item-consume, interact, block-break, block-place, damage, kill, advancement, command-preprocess, chat)
- Per-command options: delay, chance, cooldown, perm, if, group
- Sleep-style sequencing between commands
- Scheduled commands: interval, daily, weekly, once
- Optional PlaceholderAPI and LuckPerms support
- Debug logging and dry-run mode
- Event rate limiting

## Quick start
1) Drop the JAR into your server plugins folder.
2) Start the server to generate config.
3) Edit `plugins/CommandScheduler/config.yml`.
4) Run `/commandscheduler update-config` after upgrades to merge new defaults.
5) Run `/commandscheduler reload`.

## Commands
- `/commandscheduler reload` - reloads config
- `/commandscheduler update-config` - export missing keys to `config-missing.yml`
- `/commandscheduler update-config --dry-run` - report missing keys only


## Config update
- `/commandscheduler update-config` - writes missing default keys to `plugins/CommandScheduler/config-missing.yml` (does not modify your config.yml)
- `/commandscheduler update-config --dry-run` - report missing keys only
- When there are no missing keys, `config-missing.yml` is cleared.

## Permissions
- `commandscheduler.reload` - allows `/commandscheduler reload` (default: op)
- `commandscheduler.update` - allows config/commands update commands (default: op)

## Durations
Duration fields accept either seconds or a suffix:
- `30` or `30s`
- `5m`
- `2h`
- `1d`
- `1w`

## Logging (config.yml)
```
logging:
  enabled: true
  debug: false    # logs skip reasons
  dry-run: false  # logs commands but does not execute
  prefix: "[CommandScheduler] "
```

## Basic config example
Minimal weekly console command and a simple join message:
```yaml
logging:
  enabled: true
  debug: true

join:
  enabled: true
  console:
    - "say Welcome %player%"
  player: []

schedule:
  enabled: true
  timezone: "server"
  weekly:
    saturday-reward:
      enabled: true
      day: "SATURDAY"
      time: "10:35"
      interval-weeks: 1
      console:
        - "say Weekly reward time!"
      player: []
```

## Advanced config example
Mix of events, per-command options, and schedule entries with per-entry enabled flags:
```yaml
logging:
  enabled: true
  debug: true
  dry-run: false

join:
  enabled: true
  cooldown: 30m
  delay: 5s
  rate-limit: 3s
  cooldown-mode: defer
  console:
    - "sleep 3"
    - "say Welcome %player% | chance=0.75"
    - "say VIP join | perm=myserver.vip"
  player:
    - "help"

sections:
  enabled: true
  command: "say Section reward for %player%"
  blocks:
    - "00:00-05:59|A"
    - "06:00-11:59|B"
    - "12:00-17:59|C"
    - "18:00-23:59|D"
  commands:
    A:
      - "excellentcrates:crate give %player% quest 1"
    B:
      - "excellentcrates:crate give %player% quest 2"

schedule:
  enabled: true
  timezone: "America/New_York"
  catchup-minutes: 5
  interval:
    every-6-hours:
      enabled: true
      every-hours: 6
      console:
        - "say Interval reward!"
  daily:
    reset:
      enabled: true
      time: "00:00"
      interval-days: 1
      console:
        - "say Daily reset!"
  weekly:
    friday-reward:
      enabled: true
      day: "FRIDAY"
      time: "20:00"
      interval-weeks: 1
      console:
        - "say Weekly rewards available"
  once:
    launch:
      enabled: true
      datetime: "2026-02-01 18:00"
      console:
        - "say Launch event!"
```

## Event sections
Each event section supports:
- `enabled`
- `cooldown` (duration)
- `delay` (duration)
- `rate-limit` (duration, per player)
- `cooldown-mode` (skip or defer)
- `console` and `player` command lists

### Example event
```yaml
join:
  enabled: true
  cooldown: 30m
  delay: 5s
  rate-limit: 3s
  cooldown-mode: defer
  console:
    - "sleep 5"
    - "say Welcome %player%"
  player:
    - "help"
```

## Per-command options
- `delay` (duration)
- `chance` (0.0-1.0)
- `cooldown` (duration)
- `perm` (permission node)
- `if` (conditions)
- `group` (LuckPerms group)
- `time` (time range, e.g. 06:00-11:59)
- `section` (per-player per-day section lock)

Example:
```yaml
  - "say hi | delay=5s | chance=0.5 | cooldown=10m | perm=example.use | if=%some_placeholder%==yes | group=vip | time=06:00-11:59 | section=morning"
```

### Conditions
- `if=left==right`
- `if=left!=right`
- `if=left~regex`

## Sleep-style sequencing
Use `sleep` or `wait` lines to delay the next command in a list:
```yaml
console:
  - "sleep 5"
  - "command A"
  - "sleep 15"
  - "command B"
```

## Scheduling (wiki-style guide)

### Schedule types
- `interval` - rolling schedule based on last run (e.g., every 6 hours)
- `daily` - fixed time of day
- `weekly` - fixed day + time
- `once` - one-time run at a specific date/time

### Naming entries (important)
Under each schedule type, the entry name is arbitrary. You can add as many as you want.

Example with multiple weekly entries:
```yaml
schedule:
  weekly:
    friday-reward:
      day: "FRIDAY"
      time: "20:00"
      interval-weeks: 1
      console:
        - "say Weekly rewards available"

    monday-reset:
      day: "MONDAY"
      time: "08:00"
      interval-weeks: 1
      console:
        - "say Weekly reset!"
```

### Interval schedule (rolling)
```yaml
schedule:
  enabled: true
  interval:
    every-6-hours:
      enabled: true
      every-hours: 6
      console:
        - "say Interval reward!"
```

### Daily schedule (fixed time)
```yaml
schedule:
  enabled: true
  daily:
    reset:
      enabled: true
      time: "00:00"
      interval-days: 1
      console:
        - "say Daily reset!"
```

### Weekly schedule (fixed day + time)
```yaml
schedule:
  enabled: true
  weekly:
    friday-reward:
      enabled: true
      day: "FRIDAY"
      time: "20:00"
      interval-weeks: 1
      console:
        - "say Weekly rewards available"
```

### One-time schedule
```yaml
schedule:
  enabled: true
  once:
    launch:
      enabled: true
      datetime: "2026-02-01 18:00"
      console:
        - "say Launch event!"
```

### Catch-up window
Global catch-up window:
```yaml
schedule:
  enabled: true
  catchup-minutes: 1
```
Per-entry override:
```yaml
schedule:
  daily:
    reset:
      enabled: true
      catchup-minutes: 5
```

### Data cleanup
Prunes old schedule tracking data in `data.yml`:
```yaml
schedule:
  cleanup-days: 30   # 0 to disable
```

### Command failure log
If a command fails to execute (returns false or throws), it is appended to:
`plugins/CommandScheduler/command-errors.log`

## Placeholders and console vs player
- `%player%`, `%uuid%`, etc. only resolve when a player is provided.
- Console schedules have no player context, so placeholders that require a player will not resolve.
- Use `player:` lists (run as player) or placeholders that are server/global if you need player-specific data.


## Time-of-day sections (advanced)
Split a day into blocks and run different commands based on server time (uses `schedule.timezone` if set):
```yaml
join:
  enabled: true
  console:
    - "say Section 1 reward | time=00:00-05:59"
    - "say Section 2 reward | time=06:00-11:59"
    - "say Section 3 reward | time=12:00-17:59"
    - "say Section 4 reward | time=18:00-23:59"
```
If the end time is before the start time, the range wraps midnight (e.g. `22:00-02:00`).


## Per-section rewards (join + boundary, no doubles)
Use `section=` to ensure a player only gets a section reward once per day, even if they join near a boundary.
```yaml
join:
  enabled: true
  console:
    - "command A | time=00:00-05:59 | section=A"
    - "command B | time=06:00-11:59 | section=B"
    - "command C | time=12:00-17:59 | section=C"
    - "command D | time=18:00-23:59 | section=D"

schedule:
  enabled: true
  daily:
    section-a:
      time: "00:00"
      player:
        - "command A | section=A"
    section-b:
      time: "06:00"
      player:
        - "command B | section=B"
    section-c:
      time: "12:00"
      player:
        - "command C | section=C"
    section-d:
      time: "18:00"
      player:
        - "command D | section=D"
```

## Sections (simplified)
If you want the 6-hour section rewards without writing join + schedule manually, use `sections`:

```yaml
sections:
  enabled: true
  blocks:
    - "00:00-05:59|A"
    - "06:00-11:59|B"
    - "12:00-17:59|C"
    - "18:00-23:59|D"
  commands:
    A:
      - "excellentcrates:crate give %player% quest 1"
    B:
      - "excellentcrates:crate give %player% quest 2"
    C:
      - "excellentcrates:crate give %player% quest 3"
    D:
      - "excellentcrates:crate give %player% quest 4"
```

- Players get the section's commands when they **join during that section**.
- Players who stay online get the next section at the **boundary time** (00:00/06:00/12:00/18:00).
- No duplicate rewards within the same day per section.

## Notes
- Interval schedules are rolling (based on last run time).
- Daily/weekly schedules run at fixed times.
- Sleep lines delay the next command in the list.
- If a player is offline when a delayed command fires, it is skipped.
- `data.yml` stores scheduler state and deferred cooldowns; avoid editing it.


## Command aliases
You can use built-in aliases or define your own in config.yml:

```yaml
command-aliases:
  - cs
  - scheduler
  - cmdscheduler
```

