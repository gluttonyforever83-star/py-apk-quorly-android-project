# Quorly Android build

1. Put `buildozer.spec` in the same folder as `main.py`.
2. Put `.github/workflows/build.yml` at that exact path in your repository.
3. Commit and push to `main` or `master`, or start the workflow manually in GitHub Actions.
4. Download `quorly-debug-apk` from the completed workflow's Artifacts.

The workflow installs Android platform 35 and stable Build Tools 35.0.0 before running Buildozer.
`android.skip_update = True` prevents Buildozer from trying to fetch the unavailable
`build-tools;38.0.0rc1` package. If you change Android API/build-tools versions, install
the matching SDK packages in the workflow before building.
