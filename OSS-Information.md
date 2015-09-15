`REX-Ray` strives to be a responsible OSS project.  The project and the EMC {code} team is committed to embracing the community to develop the project in all aspects.  We hold ourselves at a very high standard in terms of transparency and visibility of the project.  If you have questions relating to the project, please either post [Github Issues](https://github.com/emccode/rexray/issues), join our Slack channel available by signup through [community.emc.com](https://community.emccode.com) and post questions into `#project-rexray`, or reach out to the maintainers directly.

Maintainers
===========

Name|Github User
-----|-----
Andrew Kutz|github.com/akutz
Clint Kitson|github.com/clintonskitson

Basics
======

As of the `0.2` release candidates, the project has gone through structural changes to align to standard OSS methodologies.  Please review the following information which outlines some of this.  

Branching
=========
The project expects that branching will be named in standard ways.  Please submit Pull Requests with branch names that match the following two types: `feature/branch_name`, or `bugfix/branch_name`.

Versioning
==========
The project is leveraging standard semantic versioning.  For example, `0.1.2-rc3+4+dirty` as reported through `rexray version` would mean the following.

Type|Description
----|----
0|Major
1|Minor
2|Patch
rc3|Release
4|Commits after release
dirty|Whether binary is built with uncommitted code



Continuous Integration
======================
The project is leveraging [Travis-CI](https://travis-ci.org/emccode/rexray) for testing each build as it is checked in and distribute artifacts to proper locations.  

Artifacts
=========
Artifacts are available in two main locations and installed via numerous methods.  You can find them at the releases page at [Github](https://github.com/emccode/rexray/releases), in addition to [Bintray](https://bintray.com/akutz/generic/rexray/view).

Roadmap
========
See the issues filed with a [roadmap](https://github.com/emccode/rexray/labels/roadmap) label.

Releases
========

Milestone|Maintainer|Target Date|Goals
---------|-----------|-----|----
0.2|@akutz|09/30/2015|[Release 0.2](https://github.com/emccode/rexray/wiki/Release-0.2)
0.3|@akutz||