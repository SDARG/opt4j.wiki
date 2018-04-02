Create a new release with the following settings:
* _tag version:_ the next version string according the rules of [semantic versioning](http://semver.org), for example `v3.2`
* _target:_ always the master branch
* _release title:_ is used on Github in the list of releases. Most important change(s).
* _description:_ list all changes (not the commits) since the last release
* click publish release

Then, Travis
* builds the release (should of course be green, as master has been before)
* upload artefacts to Github (see .travis.yml)
* uploads new website to gh-pages

Then, manually upload files to Maven central with
* `git checkout <TAGNAME>`
* `./gradlew clean uploadArchives`
* Check and submit jars at https://oss.sonatype.org/