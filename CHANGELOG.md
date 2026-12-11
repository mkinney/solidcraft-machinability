# Changelog

Each release has a section `## [x.y.z]`; the release workflow publishes that section as the
release notes and refuses a tag without one.

## [Unreleased]

## [0.1.0] - 2026-12-10

First release of the machinability plugin.

- A ribbon button and a docked panel rate the design open in SolidCraft: a score, a verdict, the setups it needs, and a table of findings - thin walls, deep holes, sharp inside corners, faces a tool cannot reach, and the other checks of the machinability tool.
- It reads the open design itself: no file to save or pick, no account, and no network.
- The same settings as the machinability web page: material, tool directions, smallest tool radius, stock and machine travel.
- A click on a finding marks its faces; "Apply fix" rounds sharp inside corners in the open design.
