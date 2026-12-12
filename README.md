# Iris for Mac: releases

This repository only holds the signed Mac app of Iris and its update feed. The source code is not here.

## What Iris is

Iris is a Mac app that runs a personal assistant session on your Mac and lets you talk to it from your iPhone. Messages between the phone and the Mac go through a relay and are end-to-end encrypted. The relay sees only encrypted data.

## You need an invite

Iris works only with an invite to a relay. Without an invite the app installs and opens, but it cannot connect a Mac or pair a phone. The relay refuses every connection that has no invite or pairing.

## Requirements

- macOS 15 or later on a Mac with Apple silicon
- Claude Code, set up and signed in on the Mac
- An invite to an Iris relay

## Download

Get the newest release from [Releases](https://github.com/son-of-w/iris-mac-releases/releases/latest):

- `Iris-x.y.z.dmg`: open it and drag Iris to Applications.
- `Iris-x.y.z.zip`: the same app, used by the app's own updater.

After the first install, Iris checks this repository's `latest.json` at start and once a day. When a newer version is listed, Iris shows it with its notes. It installs the new version only when you click Install. You can switch the check off in Settings › General.

## Check your download

Each release lists the SHA-256 of both files. Compare it with your file:

```
shasum -a 256 ~/Downloads/Iris-0.5.2.dmg
```

Check that Apple has notarised the app and that it is signed by the right developer:

```
spctl -a -vv -t open --context context:primary-signature ~/Downloads/Iris-0.5.2.dmg
codesign -dv --verbose=2 /Applications/Iris.app 2>&1 | grep -E 'Identifier|TeamIdentifier|Authority'
```

The expected values:

- `source=Notarized Developer ID`
- `Identifier=com.xondesigns.iris.mac`
- `TeamIdentifier=5J72W5PTY4`
- `Authority=Developer ID Application: Xon Designs LLC (5J72W5PTY4)`

The built-in updater checks all of these before it installs anything. It also checks the SHA-256 and that the new version is newer than the installed one. `latest.json` only points to the file; it cannot make Iris install anything that fails these checks.

## Licences

Iris includes third-party software: tmux, libevent, utf8proc, age, the Go runtime and Rust crates. Their licences are in [licenses/](licenses/) and inside the app in `Iris.app/Contents/Resources/licenses/`.

Iris itself: Copyright Xon Designs LLC. Free to use, not to redistribute or modify; no warranty.

## No warranty

Iris is provided "as is", without warranty of any kind, express or implied, including the warranties of merchantability, fitness for a particular purpose and non-infringement. In no event shall the authors be liable for any claim, damages or other liability arising from the use of the software.
