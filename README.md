# atrium-apt (beta)

> **Beta.** This is the starting point for Atrium OS updates. Packages here are early and will change as Atrium grows.

Apt repository for Atrium OS's own packages (branding, desktop theme, boot theme).
Ubuntu's packages still come from Ubuntu; this repo only carries the `atrium-*` packages.

Atrium OS systems read it from `/etc/apt/sources.list.d/atrium.sources`:

```
Types: deb
URIs: https://originlife.github.io/atrium-apt/
Suites: stable
Components: main
Signed-By: /usr/share/keyrings/atrium-archive-keyring.gpg
```

Signing key fingerprint: `3D7C A37D E050 0900 6743  88D5 8849 E8E4 1D1E 93FC`

Publishing a new version: build the packages, run `05-publish-apt-repo.sh` from the Atrium OS build files, then commit and push.
