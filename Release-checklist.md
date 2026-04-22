"Subpackages" are:
- https://github.com/cuny-academic-commons/cbox-theme
- https://github.com/cuny-academic-commons/openlab-theme
- https://github.com/cuny-academic-commons/cbox-openlab-core

1. Perform any necessary releases and version bumps for sister packages:
   * https://github.com/openlab-at-city-tech/openlab-private-comments
   * https://github.com/openlab-at-city-tech/wp-grade-comments
   * https://github.com/openlab-at-city-tech/openlab-badges
   * https://github.com/openlab-at-city-tech/openlab-portfolio
   * https://github.com/openlab-at-city-tech/openlab-attributions
1. Bump subpackage versions
   * `cbox-theme` - style.css
   * `openlab-theme` - style.less, package.json, then run `npm run build && npm run set-version` THEN bump in `style.css`
   * `cbox-openlab-core` - cbox-openlab-core.php, package.json, then run `npm run set-version`
1. Tag and repo cleanup for each package:
   * Create tag
   * Merge dev branch to master branch
   * Create new bleeding edge branch (major versions) or merge to bleeding edge branch (minor versions)
   * Bump package versions to next alpha
   * (For repos with milestones) Close completed GitHub milestone
   * (For repos with milestones) Create new milestone(s): next minor, and next major (if doesn't yet exist)
1. In commons-in-a-box package definitions, change URLs endpoints for subpackage downloads
1. _(Following steps are in commons-in-a-box branch, eg 1.1.x)_ Update readme.txt changelog
1. Update changes in changelog.php in both packages `admin/templates/*/changelog.php`
1. Bump cbox version in readme and loader header
1. Bump cbox upgrade date string and also inline version definition
1. Bump stable tag in readme.txt
1. Build distro using `cbox-distro`. I usually do this in a separate `distro` branch (deleting old one if it exists)
1. Run `cbox-strings` utility.
1. Generate .pot file and commit to repo `wp i18n make-pot . languages/commons-in-a-box.pot --domain=commons-in-a-box`
1. Test fresh install with distro package
1. `svn up` on separate checkout 
1. Copy files from Git checkout to svn `trunk`. `rsync --avz /from/ /to/ --exclude=.git --exclude=vendor --exclude=.gitignore --exclude=.travis.yml`
1. `svn cp` to create new tag, and `svn ci`. Release is live.
1. Create Git tag; merge branch to master; merge branch to bleeding edge branch (minor releases) or create new bleeding edge branch (major releases)
1. Close GitHub milestone and create new one(s)
1. Blog post on commonsinabox.org
1. Crossblog on dev.commons.gc.cuny.edu
1. Update commonsinabox.org, demo.commonsinabox.org, openlabdemo.commonsinabox.org to latest