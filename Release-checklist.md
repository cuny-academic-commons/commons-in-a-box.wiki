"Subpackages" are:
- https://github.com/cuny-academic-commons/cbox-theme
- https://github.com/cuny-academic-commons/openlab-theme
- https://github.com/cuny-academic-commons/cbox-openlab-core

## How builds work

Pushing **any tag** to commons-in-a-box runs the [Build WP-Ready Plugin](https://github.com/cuny-academic-commons/commons-in-a-box/actions/workflows/build-release.yml) action. It runs `bin/build-dist`, which:
- downloads the pinned GitHub packages into `includes/zip/` and points the package definitions at them (`cbox-distro`)
- extracts cbox-openlab-core and openlab-theme strings into `languages/strings/` (`cbox-strings`)
- generates `languages/commons-in-a-box.pot`
- zips everything not listed in `.distignore`

The zip is attached to a GitHub release for the tag. Tags containing `alpha`, `beta` or `rc` (and `test-*` tags) are published as **pre-releases**, with release notes taken from that version's `readme.txt` changelog.

- To build the same zip locally without tagging: `bin/build-dist` (output in `dist/`). It builds the last commit, so commit first.
- To test changes to the build itself, push a `test-X.Y.Z-alpha` tag, then delete the release and tag afterward (`gh release delete <tag> --yes --cleanup-tag`).
- The tag must be on a branch that contains `.github/workflows/build-release.yml` (1.8.x and later).

| | Beta | Final |
|---|---|---|
| Parts | A, B | A, B, C, D |
| Version string | `X.Y.Z-betaN` | `X.Y.Z` |
| `Stable tag` bump | No | Yes |
| GitHub release | Pre-release | Release |
| wordpress.org | No | Yes |

## A. Prepare (beta and final)

1. Perform any necessary releases and version bumps for sister packages:
   * https://github.com/openlab-at-city-tech/openlab-private-comments
   * https://github.com/openlab-at-city-tech/wp-grade-comments
   * https://github.com/openlab-at-city-tech/openlab-badges
   * https://github.com/openlab-at-city-tech/openlab-portfolio
   * https://github.com/openlab-at-city-tech/openlab-attributions
1. Bump subpackage versions (betas use e.g. `1.8.2-beta1`):
   * `cbox-theme` - style.css
   * `openlab-theme` - style.less, package.json, then run `npm run build && npm run set-version` THEN bump in `style.css`
   * `cbox-openlab-core` - cbox-openlab-core.php, package.json, then run `npm run set-version`
1. Tag each subpackage. **Final releases only**, also:
   * Merge dev branch to master branch
   * Create new bleeding edge branch (major versions) or merge to bleeding edge branch (minor versions)
   * Bump package versions to next alpha
   * (For repos with milestones) Close completed GitHub milestone
   * (For repos with milestones) Create new milestone(s): next minor, and next major (if doesn't yet exist)
1. _(Remaining steps are in the commons-in-a-box version branch, e.g. 1.8.x)_ In the package definitions (`includes/{classic,openlab}/`), change URL endpoints for subpackage downloads.
   * The build clones cbox-openlab-core and openlab-theme at their pinned tags, and fails if a tag doesn't exist yet.
1. Update readme.txt changelog. The GitHub release notes are taken from the `= X.Y.Z =` section, so add at least a draft before tagging a beta.
1. Update changes in changelog.php in both packages `admin/templates/*/changelog.php`
1. In `loader.php`, bump the `Version:` header, `$this->version`, and `$this->revision_date`.
1. **Final releases only:** bump `Stable tag` in readme.txt.
1. Commit and push the version branch.

## B. Tag and build (beta and final)

1. Tag and push, e.g. `git tag -a 1.8.2-beta1 -m "1.8.2-beta1" && git push origin 1.8.2-beta1`
1. Wait for the [build action](https://github.com/cuny-academic-commons/commons-in-a-box/actions/workflows/build-release.yml) to finish (a few minutes). The zip appears on the [Releases](https://github.com/cuny-academic-commons/commons-in-a-box/releases) page.
1. Test a fresh install with that zip.

> **Beta release: stop here.** Share the release link with the team. For another beta round, make fixes, bump to `-beta2` (step A7, or A4 if pins changed), and tag again.

## C. Release to wordpress.org (final only)

1. Download the zip from the release, and unzip it to an empty directory:
   ```
   gh release download 1.8.2 -R cuny-academic-commons/commons-in-a-box -p '*.zip' -D /tmp/cbox-release
   unzip -q /tmp/cbox-release/commons-in-a-box-1.8.2.zip -d /tmp/cbox-release
   ```
1. `svn up` on separate checkout
1. Sync the built plugin into trunk, and register added/removed files:
   ```
   rsync -a --delete --exclude=.svn /tmp/cbox-release/commons-in-a-box/ trunk/
   svn status trunk | awk '/^\?/ {print $2}' | xargs -r svn add
   svn status trunk | awk '/^!/ {print $2}' | xargs -r svn rm
   svn status trunk   # review
   ```
1. `svn cp trunk tags/1.8.2`, and `svn ci`. Release is live.

## D. Wrap up (final only)

1. Merge version branch to master; merge to bleeding edge branch (minor releases) or create new bleeding edge branch (major releases)
1. Close GitHub milestone and create new one(s)
1. Blog post on commonsinabox.org
1. Crossblog on dev.commons.gc.cuny.edu
1. Update commonsinabox.org, demo.commonsinabox.org, openlabdemo.commonsinabox.org to latest