# Heddle

Heddle is version control for people and agents. Each task gets its own thread in its own directory.

## Install the CLI

```sh
curl -fsSL https://heddle.sh/install.sh | sh
```

## First steps

Try Heddle in an existing Git checkout or an empty directory without an account.

```sh
heddle init                            # Start a workspace
heddle work --human "add a greeting"    # Start a task on its own thread
```

Run the `cd` command that Heddle prints to enter the thread's workspace.

```sh
echo hello > a.txt                     # Make a change
heddle status                          # See what changed
heddle capture -m "add greeting"        # Record the change
heddle land --no-push                   # Merge the thread into its target locally
```

See the docs for sharing your work and signing up with an invite code.

If you use `git clean` in a project with Heddle, add `-e .heddle`. Without it, Git can delete `.heddle`, where Heddle keeps everything you've captured.

[Heddle docs](https://heddle.sh/docs)

This repository holds the previous Heddle CLI’s source and its [guide](README-previous-cli.md).

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
