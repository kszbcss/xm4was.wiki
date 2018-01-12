# Introduction #

Follow these steps to release a new version of XM4WAS.

  0. Ensure line endings in `xm4was-distribution\src\main\scripts\install.sh` are LF and not CRLF!

  1. Ensure that the sources are up-to-date:

    git pull

  2. Set project version to release version with the Tycho Versions plugin:

    mvn org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=0.4.0.beta14

  3. Build the project:

    mvn clean install

  4. If the build succeeds, commit the changed files:

    git commit -am "prepare for release"
    git push

  5. Create a release tag:
    
    git tag -a 0.4.0.beta14 -m "0.4.0.beta14"
    git push --tags

  8. Upload the distribution to [Bintray](https://bintray.com/pvdbosch/generic/xm4was)

  9. Increment to next development version

    mvn org.eclipse.tycho:tycho-versions-plugin:set-version -DnewVersion=0.4.0-SNAPSHOT

  10. Commit the changes:

    git commit -am "increment to next development version"
    git push