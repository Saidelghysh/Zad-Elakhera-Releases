# Zad Elakhera — Android Releases

This repository hosts **public Android release packages only** for the Zad Elakhera app.

- The application source code remains in the private repository: https://github.com/Saidelghysh/Zad-Elakhera-App
- Download the latest APK from the [Releases page](https://github.com/Saidelghysh/Zad-Elakhera-Releases/releases/latest).
- Update metadata is published at [latest.json](https://raw.githubusercontent.com/Saidelghysh/Zad-Elakhera-Releases/main/latest.json).

## Important
Android accepts an in-place APK update only when it is signed with the same application signing key as the installed version. Keep the release keystore and its passwords backed up securely. Never commit keystores, passwords, or signing keys to this public repository.

The first release using a newly created signing key may require uninstalling the previous differently-signed build. This can remove local app data. Do not uninstall an existing installation until the signing-key continuity has been verified.
