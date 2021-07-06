# Current release

See [releases list](https://github.com/DARMA-tasking/vt/releases) for [the latest stable release](https://github.com/DARMA-tasking/vt/releases/latest) of `vt`.

# Release process

- Weekly beta releases are following the latest changes on `develop` branch:
  - branch off of `develop` [as usual](https://github.com/DARMA-tasking/vt/wiki/Pull-Requests) and create a PR targeting `main`
  - prepare release notes draft on [GitHub Releases](https://github.com/DARMA-tasking/vt/releases) page
  - decision to merge into `main` branch is taken during _DARMA weekly technical meeting_ (happens at Tuesday)
  - publish the beta release and create appropriate tag.
- Once the release is considered stable (again at _DARMA weekly_), `vt`'s version is updated and a new stable tag is created:
  - increase the version number in `VERSION` and top-level `CMakeLists.txt`
  - remember to create PRs for both `develop` and `main` to keep the branches in sync
  - create new release and tag on GitHub.

Note: `checkpoint`'s version should be kept in sync with `vt`'s.