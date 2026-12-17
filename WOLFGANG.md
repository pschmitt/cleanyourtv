# This fork

`main` follows [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv). `wolfgang` is that plus a few
commits for one Google TV Streamer: a weather line under the date (global setting `tvhome_weather`), no
greeting and a short date.

To update: `git fetch upstream && git rebase upstream/main`, push, then tag `v<launcher version>-wolfgang.<n>`.
The release workflow builds and attaches the APKs.
