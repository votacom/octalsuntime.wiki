Before creating a new (major/minor/patch) release, make sure that the latest master branch satisfies the following:
* The [version code](https://github.com/votacom/octalsuntime/blob/master/app/build.gradle#L13) is incremented by 1 in build.gradle compared to the last release
* The [version name](https://github.com/votacom/octalsuntime/blob/master/app/build.gradle#L14) is updated in gradle.build, adhering to the [semantic versioning](http://semver.org/) guidelines.
* The [fastlane metadata](https://github.com/votacom/octalsuntime/tree/master/fastlane/metadata/android/en-US) is updated:
  * If necessary, update short_description and full_description
  * A new [changelog file](https://github.com/votacom/octalsuntime/tree/master/fastlane/metadata/android/en-US/changelogs) is created, named \<version code\>.txt

Once these criteria are met, release by doing the following:
* In github, create a release from the latest master branch and tag it with "v\<version name\>" (e.g. v1.0.4)
* F-Droid's build mechanism should automatically detect the new version on github, build and sign the new release's APK, and publish it in the F-Droid public repository. Double-check that the automatic F-Droid build succeeds, e.g. on the [F-Droid Monitor](https://monitor.f-droid.org/builds), or by checking methods in the [FAQ](https://gitlab.com/fdroid/wiki/-/wikis/FAQ).