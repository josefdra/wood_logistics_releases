# Wood Logistics — release artifacts

Public release assets (Windows installers etc.) for the **Wood Logistics**
Flutter app. The source code lives in the private `wood_logistics`
repository.

Each tagged release attaches the Windows installer `.exe`. The latest
build is always reachable at a stable URL:

```
https://github.com/josefdra/wood_logistics_releases/releases/latest/download/install_holz_logistik.exe
```

That URL is referenced by the server-side update gate (see the
`offline_first_sync` repo) so an outdated client gets a one-tap
"Update öffnen" button pointing at the current installer.

iOS and Android distribution goes through their respective stores:

- App Store: <https://apps.apple.com/us/app/holz-logistik/id6739147373>
- Play Store: <https://play.google.com/store/apps/details?id=com.draexl_it.holz_logistik>
