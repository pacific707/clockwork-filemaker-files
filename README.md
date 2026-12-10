# Clockwork FileMaker Template

This repository hosts **CWFM_Template.fmp12**, a FileMaker starter database for
[Clockwork](https://monolithicapps.com), the time-tracking app for Mac, iPhone and iPad.

## What it's for

Clockwork can sync projects, tasks and time entries with a FileMaker database. If you
don't already have a database set up for that, CWFM_Template gives you one to start from:
the tables, fields, scripts and privilege sets Clockwork expects, ready to host on
FileMaker Server.

## How to get it

You don't need to download it from here. When you add a FileMaker integration in
Clockwork (Settings → Integrations), the setup walks you through getting the template
and hosting it.

The file is published as a release download, alongside `manifest.cwm`: a signed list of
each file's size and checksum. Clockwork checks every download against it, so a changed
or damaged file is never used.

## Versions

Each release (`files-1`, `files-2`, …) replaces the one before. Clockwork always reads
the latest release, so a new version reaches the app without an app update.
