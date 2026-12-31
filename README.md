# heroku-buildpack-sourceversion

Writes the commit being built to a file, so that a running app can report exactly which code it's running.

Heroku only sets [`SOURCE_VERSION`](https://devcenter.heroku.com/articles/buildpack-api) during the build. This buildpack saves it to `.source_version` in the app's root folder, where the app can read it later.

For a push to Heroku, it's the full commit SHA. For a build started with Heroku's Builds API, it's whatever version the caller gave. The file is empty if there isn't one, and the build carries on.

## Setup

Add the buildpack to the app: `heroku buildpacks:add https://github.com/yipy-io/heroku-buildpack-sourceversion.git`

This puts it last, and Heroku takes an app's default start command from the last buildpack. This one doesn't have any, so an app without a `Procfile` needs one, or needs this buildpack earlier in the list (`--index 1` puts it first).

## Tests

`test/run` runs the buildpack and checks the file it writes.
