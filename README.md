# Waypoint updates

Firefox reads `updates.json` here to update Waypoint automatically. This repository holds only Mozilla-signed `.xpi` files and that list. The source code is in the private `waypoint` repository.

Firefox installs a version only if Mozilla signed it for `waypoint@avoscadado` and its SHA-256 hash matches `updates.json`. New versions are added by `scripts/release-mac.sh` in the `waypoint` repository.
