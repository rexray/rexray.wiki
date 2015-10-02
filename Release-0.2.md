REX-Ray 0.2
===

- Responsible OSS Project
  - Simple install `curl -sSL https://dl.bintray.com/emccode/rexray/install | sh -`
  - Release tags are now being used to signify stable builds
  - Travis-CI is responsible for doing Continuous Integration upon checkin of code
  - Bin/RPM/Deb artifact distribution is taking place from Travis-CI upon propery builds and the existence of specific tags
  - A `Makefile` is now being used during the build process
  - Use of Go `1.5` and [vendoring](https://docs.google.com/document/d/1Bz5-UB7g2uPBdOx-rw5t9MxJwkfpx90cqG9AFL0JAYo/edit) external packages through [Glide](https://github.com/Masterminds/glide)
  - Configuration via YAML/JSON files or environment variables
  - Semantic versioning and version reporting
  - Standard branching
  - Badges reporting code coverage, build status, and latest release on Github page
  - Standard logging through `logrus` and enhanced reporting debugging of variables using [golf](https://github.com/akutz/golf)
  - Dependencies locked at a commit level per release
- Foundational changes
 - Merged [rexraycli](https://github.com/emccode/rexraycli) into the `REX-Ray` project and simplified CLI interaction
 - `REX-Ray` is now ran using a single daemon that launches multiple configurable instances
- New Features
 - Docker Volume options are now capable to be passed from Docker with `docker volume create`
 - Volume options include IOPS, volume type, size, create volume from volume/snapshot
 - There is now an Administrative API that will allow `REX-Ray` to be managed remotely
 - Installation of the `REX-Ray` service is easily done through `rexray service install` irrespective of init software of `SystemV` or `SystemD`.
 - CoreOS simple install support