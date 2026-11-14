# arena-planners

Navigation planners for [Arena](https://github.com/voshch/Arena). Each runs in its own venv behind the [arena_planners](https://github.com/arena-planners/arena_planners) bridge.

- [arena_planners](https://github.com/arena-planners/arena_planners): the SDK and bridge, with every planner registered as a submodule under `planners/`.
- [Planner contract](https://github.com/arena-planners/arena_planners/blob/jazzy/planners/README.md): the files a planner repo carries, its manifest and what `step()` returns.
- [template](https://github.com/arena-planners/template): a working planner with tests and CI to start from.

## New planner

```sh
gh repo create arena-planners/<name> --template arena-planners/template --public
```

Then follow the steps in the [template's README](https://github.com/arena-planners/template#new-planner).

## Run a planner in Arena

```sh
arena launch robot.mobile:=drl robot.mobile.planner:=<name>
```
