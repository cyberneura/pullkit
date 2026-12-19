# What pullkit can do

pullkit shows how far each of your Git repositories is from `origin`, and pulls and builds the ones that are
behind. It runs in the terminal, or in a window with `pullkit --gui`.

![Opening the list, selecting the outdated repositories with "o" and syncing them](images/demo.gif)

- [See every repository's state on one screen](#see-every-repositorys-state-on-one-screen)
- [Select only the repositories that are behind](#select-only-the-repositories-that-are-behind)
- [Pull and build several repositories at once, and watch each one](#pull-and-build-several-repositories-at-once-and-watch-each-one)
- [Repositories that are not safe to pull are skipped](#repositories-that-are-not-safe-to-pull-are-skipped)
- [The same in a window](#the-same-in-a-window)
- [Use it from scripts and cron](#use-it-from-scripts-and-cron)
- [It never stops to ask for a password](#it-never-stops-to-ask-for-a-password)

## See every repository's state on one screen

![The list of eight repositories with the local and remote commit dates and differences such as "2 days behind", "1 day ahead", "diverged by 2 days" and "unavailable"](images/status-list.png)

Run `pullkit` and every repository in `~/.config/pullkit/config.yaml` is listed with the date of its latest local
commit, the date of the latest commit on `origin`, and the difference in words: `up to date`, `2 days behind`,
`3 hours ahead`, or `diverged by 5 days` when each side has commits the other does not. A repository whose remote
cannot be read shows `unavailable`, and one with uncommitted changes shows `Dirty`.

The list appears at once with `fetching...` in each row, and each row fills in when its fetch comes back.
Names in Japanese or with emoji line up with the rest.

```yaml
repos:
  - name: web-shop
    path: ~/work/web-shop
    build_command: npm run build
  - name: api-server
    path: ~/work/api-server
```

## Select only the repositories that are behind

![After pressing "o", the four repositories that are behind are selected; "diverged" and "ahead" ones are not](images/select-outdated.png)

Press `o` to select exactly the repositories that are behind `origin`, where a pull only brings in new commits.
Repositories that have diverged are left out, because a pull there would be a merge. So are the ones that are ahead,
up to date, or still fetching. Space selects one row and `a` selects all.

With `select_outdated_by_default: true` in the config, the list starts with the outdated repositories already
selected. It is off by default.

## Pull and build several repositories at once, and watch each one

![The sync screen with one pane per worker, each showing the build output of its repository](images/sync-panes.png)

Press Enter to sync. pullkit runs `git pull` in four repositories at a time (`concurrency`, 1 to 10), then the
`build_command` you wrote for that repository. Each worker has its own pane with the latest lines of its pull and
build. A failure in one repository never stops the others. When everything is done, a key press prints a summary
to the terminal.

## Repositories that are not safe to pull are skipped

Before pulling, pullkit checks each repository. One with uncommitted changes, or one that is not on `main` or
`master`, is skipped with a warning (the `infra` pane in the picture above). A pull that has not finished in 10
minutes is stopped.

## The same in a window

`pullkit --gui` opens a window with the same list, a **Select all outdated** button, **Sync selected**, and the
worker panes in a grid under the list. For a repository showing `unavailable`, the git error is in the row's
tooltip. Closing the window stops the running commands.

## Use it from scripts and cron

```bash
pullkit sync                       # sync every eligible repository
pullkit sync --only web-shop,api   # only these
pullkit sync --jobs 2              # two at a time for this run
pullkit | cat                      # a plain status table when the output is not a terminal
```

When the output is not a terminal, each line of output starts with the repository's name. At the end, every pull
or build that failed is written to stderr with its command and exit status, so a cron job that throws away stdout
still sees the failures. pullkit exits with status 1 when a repository failed.

## It never stops to ask for a password

pullkit runs git so that it cannot ask for credentials (and ssh in batch mode, unless the repository chooses its
own ssh command). Eight repositories are fetched at a time, and a fetch that has not finished in 60 seconds is
stopped; that row shows `unavailable`.
