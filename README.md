# Clinics releases

Signed Android builds of the Clinics doctors' app. This repository holds binaries only; it has no source code and no data.

## Permanent download link

https://github.com/mohammad-al-ali/clinics-releases/releases/latest/download/clinics.apk

The address never changes. It always serves the build that was last promoted (the `promote` workflow). Each build is also kept under its own tag (`clinics-<build>`) as a pre-release until it is promoted.

## Verify

Every release lists the SHA-256 of `clinics.apk`. Android installs an update only when it is signed with the same key as the installed app.

The app is for clinic staff with an account. It needs the clinic's server and an activated subscription.
