### Release
>mvn clean deploy

>mvn versions:set -DnewVersion=1.0.1

>mvn clean deploy -P release

>mvn versions:set -DnewVersion=1.0.1-SNAPSHOT

Deploy snapshot artifacts into repository https://oss.sonatype.org/content/repositories/snapshots

Deploy release artifacts into the staging repository https://oss.sonatype.org/service/local/staging/deploy/maven2

Navigate to https://oss.sonatype.org/#stagingRepositories to close

### Signature
http://central.sonatype.org/pages/working-with-pgp-signatures.html
>gpg2 --keyserver hkp://pool.sks-keyservers.net --send-keys D0DD6F80
