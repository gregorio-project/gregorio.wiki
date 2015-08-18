## List of actions to perform to release

## Common actions

These actions are mandatory for every release (including minor ones), and are to be performed after once the version is right in all files.

### Documentation updates

If the version is a real release (not a release candidate), the `CHANGELOG.md` file must be updated, and with it the `debian/changelog` file (this file has a very specific format, please be careful). If incompatible changes appeared, `UPGRADE.md` must be updated too.

### Reference guide upload

Build the reference guide: `make doc` in the `doc/` directory. Then upload the generated pdf to the release page.

### Tagging

Once the version is correctly set in the repository, the commit representing the release must be tagged as `vx.y.z`: 

    git tag -a vx.y.z -m 'Releasing version x.y.z'
    git push --tags

### Source tarball

The git repository doesn't contain genereted files (`doc/UserManual.pdf`, `fonts/*.ttf`) and contains specific development files useless to most users. Autotools provide a mechanism to build a source tarball that contains these generated files and only the files useful to the users, that's what we use to distribute Gregorio sources to end users.

To compile the source tarball:

    make dist

and to check if everything went right: 

    make distcheck

it will create `gregorio-x.y.z.tar.gz` in the main directory. This is what gets uploaded to github.

### Windows installer

The Windows installer can be built with 100% free softwares (Mingw, Wine, InnoSetup), and thus it seems fair to ask for all releases to contain it. See [the readme](https://github.com/gregorio-project/gregorio/tree/master/windows) for details on the build. Bugs found in the installer can lead to a new release.

### Release notes

The text in the [release page](https://github.com/gregorio-project/gregorio/releases) must be set to the corresponding Changelog entries.

### Release announcement

The release must be announced on the gregorio users mailing list; the mail must include the relevant entries from `CHANGELOG.md` and `UPGRADE.md`.

## Special actions

### OSX package

OSX packages cannot be built with 100% free softwares, so if no developper has access to a Mac, this step can be skipped (and help asked on the list). See [the readme](https://github.com/gregorio-project/gregorio/tree/master/macosx) for details on the build.

### Debian packages

Debian packages are a bit difficult to build, so if noone is able to handle them, this can be skipped too. The `.deb` file are built with the `build-deb.sh` script at the root of the repository. After that, they can be uploaded to [the Gregorio PPA](https://launchpad.net/~gregorio-project/+archive/ubuntu/gregorio) (ask a developer if you want to join the team).

It is also possible to build a version of any git commit using `build-deb.sh --git` (this auto-increments the changelog).