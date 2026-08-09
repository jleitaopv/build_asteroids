# Asteroids

An Asteroids clone in Python and pygame, built as the [boot.dev](https://boot.dev)
guided project.

Fly a triangular ship around the screen, shoot the drifting rocks, and watch each
one break into smaller, faster pieces. Touch a rock and the game is over.

## Running it

Requires Python 3.13+ and [uv](https://docs.astral.sh/uv/).

```bash
uv sync          # install dependencies
uv run main.py   # play
```

## Controls

| Key     | Action          |
| ------- | --------------- |
| `W`     | Thrust forward  |
| `S`     | Thrust backward |
| `A`     | Turn left       |
| `D`     | Turn right      |
| `Space` | Shoot           |

Thrust always follows the nose, so turning while accelerating curves your path.
Shooting is rate limited to one shot every 0.3s.

## How it works

Every object in the game inherits from `CircleShape`, which carries a position, a
velocity, a radius, and a `collides_with()` check based on centre distance. That
single base class is why collision works uniformly between ships, rocks and
bullets.

Objects place themselves into pygame sprite groups at construction time, via a
class-level `containers` attribute assigned in `main.py`:

| Group       | Meaning                          |
| ----------- | -------------------------------- |
| `updatable` | receives `update(dt)` each frame  |
| `drawable`  | knows how to draw itself          |
| `asteroids` | is a collision target             |
| `shots`     | is a bullet                       |

The loop only ever talks to the groups, never to individual objects, so adding a
new kind of entity means writing a class and assigning its containers — the loop
itself doesn't change.

`AsteroidField` is the exception worth knowing about: it joins `updatable` only.
It has no position and nothing to draw. It is a spawn timer wearing a sprite
costume, riding the shared update tick to release a new asteroid every 0.8s from
a random screen edge.

All movement is scaled by delta time, so speeds are in units per second and stay
consistent regardless of frame rate.

## Debug logging

`logger.py` writes two JSON Lines files, both gitignored and both truncated on
each run:

- **`game_state.jsonl`** — a snapshot of every sprite group roughly once per
  second, for the first 16 seconds.
- **`game_events.jsonl`** — discrete events as they happen: `player_hit`,
  `asteroid_shot`, `asteroid_split`.

`log_state()` takes no arguments. It inspects its caller's local variables and
discovers game state by duck typing — anything whose class name contains `Group`
is logged as a sprite group, and position, velocity, radius and rotation are read
off each sprite when present. This means it keeps working as new entity types are
added, but it also means it silently stops finding anything if the loop's state
moves out of `main()`'s local scope.

Reading a run:

```console
$ uv run main.py
$ tail -1 game_state.jsonl | python -m json.tool
```

## Development

```bash
uv run ruff check .    # lint
uv run ruff format .   # format
```

There is no test suite; the render loop is verified by running it.
