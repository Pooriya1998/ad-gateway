# Ad Gateway

The ad gateway receives new classified ads from the Sheypoor apps and forwards them to the
moderation queue.

## Build info

Every build must publish a `build-info.json` file so that support engineers can tell exactly
which commit, branch and run produced the code that is running. The expected format is in
[`docs/build-info.example.json`](docs/build-info.example.json).

The file must be produced by the pipeline from the values GitHub provides for each run.
Never write it by hand.
Hotfix: increase the login 