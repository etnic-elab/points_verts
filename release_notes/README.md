# Release notes

One folder per version, named after the `version:` in `pubspec.yaml` (without
the build number), holding one file per App Store locale:

```
release_notes/1.8.1/fr-FR.txt
```

The text is what the App Store shows under "What's New" (max 4000
characters). Write it in the same pull request as the version bump: the
"Release iOS" workflow refuses to run when the file for the current version is
missing.
