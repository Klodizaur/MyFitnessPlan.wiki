# Releasing

How a new version of MyFitnessPlan is published. This is mainly for the maintainer, but it also explains where version numbers and release notes live.

The desktop app and the TV app are released **separately**, with their own version numbers and tags.

---

## Desktop release (`vX.Y.Z`)

1. **Version number:** set the same version in `client/package.json`, `server/package.json` and `desktop/package.json`, then run `npm install` (in the root and in `desktop/`) so the lock files follow.
2. **Changelog:** add a section to `CHANGELOG.md` (format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions: [Semantic Versioning](https://semver.org/)), written for users, with **Added / Changed / Fixed**. Add upgrade notes when the database changes.
3. **Release notes:** write `RELEASE_NOTES_vX.Y.Z.md`, the text for the GitHub release.
4. **Merge** everything into `main`.
5. **Tag and push** the tag:

   ```bash
   git tag vX.Y.Z
   ```

   ```bash
   git push origin vX.Y.Z
   ```

   The **Build desktop installers** workflow builds the `.dmg` and `.exe` on GitHub's runners and attaches them to the run as artifacts.
6. **Publish:** create a GitHub Release for the tag, paste the release notes, attach the `.dmg` and `.exe`, and mark it **Latest**.
7. Update the website, [myfitnessplan.bigdeckit.com](https://myfitnessplan.bigdeckit.com), and the README if features changed.

> **Check for Updates** in the desktop app compares its version with the **Latest** GitHub release, so marking the release Latest is what tells existing users about it.

---

## TV release (`tv-vX.Y.Z`)

1. In `tv/app/build.gradle.kts`, raise **`versionCode`** (it must go up with every release) and set **`versionName`**.
2. Merge into `main`, then tag and push:

   ```bash
   git tag tv-vX.Y.Z
   ```

   ```bash
   git push origin tv-vX.Y.Z
   ```

   The **Build TV app** workflow builds `MyFitnessPlanTV-X.Y.Z.apk`. It's a signed release APK if the signing secrets are set, which is needed so updates install over the previous version. See [Building the TV App](Building-the-TV-App).
3. Publish the APK where users get it, and note it in `CHANGELOG.md`.

> ⚠️ If you publish the TV app as a GitHub Release, **don't mark it Latest**. The desktop app's update check reads the Latest release, and a TV release there would hide newer desktop versions.

---

**Related:** [Building the Desktop App](Building-the-Desktop-App) · [Building the TV App](Building-the-TV-App) · [Contributing](Contributing)
