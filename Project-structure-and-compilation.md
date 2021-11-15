## Structure

It has the classic maven/gradle directory hierarchy, with some extras
* src/main/script -> groovy example(s) of usage
* src/main/docker -> dockerfile to use to have a redis instance (used for functional tests)
* src/main/groovy -> empty for the moment
* docs/ -> javadocs, schemas, useful information
* tmp/ -> ignored dir for personal usage

I don't like to use groovy as a dependency, I try to mantain the dependencies of this proyect as low as possible.
Groovy as independet script is fine for me.

## Compilation

Simply use gradle

`gradlew clean build publishToMavenLocal`

