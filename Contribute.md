# Artifact Deploy (For contributors)

## Snapshots

Change Denv version in all pom.xml files

    mvn versions:set -DnewVersion=0.2-SNAPSHOT

Deploy snapshot to Sonatype

    mvn clean deploy

Anyway snapshots are automatically deployed to Sonatype any time there is a commit on master branch (via Circle CI)

## Releases

Change Denv version in all pom.xml files

    mvn versions:set -DnewVersion=0.2

Deploy to Maven central

    mvn clean deploy -P release -Dhttps.protocols=SSLv3 -Dforce.http.jre.executor=true
