# Conduit for Mac: releases

Downloads and the update feed for **Conduit for Mac**. This repo holds only release builds; there is no source code here.

## Install

1. Download the newest `Conduit-<version>-<build>.dmg` from [Releases](https://github.com/franciscocalderon2/conduit-releases/releases/latest).
2. Open it and drag **Conduit** to **Applications**.
3. Open Conduit from Applications.

Requires macOS 15 or later, on Apple silicon or Intel. Each build is signed with Developer ID and notarized by Apple.

## Updates

From 1.8 on, Conduit checks this repo's `appcast.xml` about once a day and offers new versions; you can also choose **Conduit › Check for Updates…**. It asks before installing anything. It accepts an update only when the download is signed with Conduit's update key (or, if that key ever changes, when the new app is signed with the same Developer ID), and every build published here is signed with Developer ID and notarized by Apple. Update checks send no information about you or your Mac.
