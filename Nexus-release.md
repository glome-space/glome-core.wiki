## Release

#### Deploy snapshot artifacts into repository https://oss.sonatype.org/content/repositories/snapshots/space/glome/

>mvn clean deploy

#### Prepare release

>mvn versions:set -DnewVersion=1.0.1

>git commit

Visit https://github.com/glome-space/glome-core/releases to release version in GIT

#### Deploy release artifacts into the staging repository https://oss.sonatype.org/#nexus-search;quick~glome

>mvn clean deploy -P release

#### Start new version

>mvn versions:set -DnewVersion=1.0.2-SNAPSHOT

#### Download snapshot and release artifacts from group https://oss.sonatype.org/content/groups/public/space/glome/

####  Download snapshot, release and staged artifacts from staging group https://oss.sonatype.org/content/groups/staging/space/glome/

## Signature
http://central.sonatype.org/pages/working-with-pgp-signatures.html
>gpg2 --keyserver hkp://pool.sks-keyservers.net --recv-keys D0DD6F80

>gpg2 --keyserver hkp://pool.sks-keyservers.net --send-keys D0DD6F80
