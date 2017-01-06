# Publishing to Sonatype

## Required Reading

See: http://www.scala-sbt.org/0.13/docs/Using-Sonatype.html

## Requirements 

### Set up PGP

See: http://www.scala-sbt.org/sbt-pgp/

Add the following to your `~/.sbt/0.13/plugins/gpg.sbt` file:

```scala
addSbtPlugin("com.jsuereth" % "sbt-pgp" % "1.0.0")

useGpg := true
gpgCommand := "/usr/local/bin/gpg"
pgpSecretRing := file("/path/to/home/.gnupg/secring.gpg")
```

Modify `gpgCommand` and `pgpSecretRing` as necessary.  You may need to install `gpg` (Mac: `brew install gpg`).

### Set up your Sonatype credentials

Create `.sbt/0.13/sonatype.sbt` with your credentials as described here: https://github.com/xerial/sbt-sonatype

## Perform the release

(1) Remove the snapshot version and perform a commit.

(2) Verify that all dependencies are on a release version, in particular `dagr`.

(3) Perform the release 

```sbt
sbt publishSigned
sbt sonatypeRelease
```

(4) Bump the version number and add `-SNAPSHOT`.

Please note that `sbt sonatypeRelease` does the following:

```sbt
sbt sonatypeClose
sbt sonatypePromote
```             