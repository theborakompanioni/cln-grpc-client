# Deployment

All modules are deployed to Maven Central in one go with [JReleaser](https://jreleaser.org/) (see `deploy.gradle`):
every module publishes to a single staging repository (`build/staging-deploy`), which is then deployed by `jreleaserDeploy`.

- **Release versions** (e.g. `25.3.0`) are uploaded as **one** deployment to the Central Portal, validated, and must
  then be published manually on https://central.sonatype.com/publishing.
- **Snapshot versions** (e.g. `25.3.0-SNAPSHOT`) are deployed to https://central.sonatype.com/repository/maven-snapshots/.

Release tags have no "v" prefix (e.g. `25.3.0`), hence the version must be passed explicitly with `-Prelease.version`.
The javadoc jar is only filled with `-PjavadocEnabled` (otherwise it is empty), which all commands below include.


## From GitHub (recommended)
Workflow [deploy.yml](.github/workflows/deploy.yml) runs the complete build (incl. all tests) and then deploys.
The deploy job waits for approval in the environment `maven-central`.

- **Release**: run `just release 25.3.0` on an up-to-date `devel`. It moves the `[Unreleased]` entries of the changelog
  under the new version, commits and creates a signed tag, but does not push. Review the commit, then push both to start
  the deployment: `git push --atomic origin devel 25.3.0`.
  After the deployment has been validated, publish it on https://central.sonatype.com/publishing.
- **Snapshot**: run the workflow manually ("Actions" → "Deploy" → "Run workflow") on the branch to deploy
  and enter a snapshot version, e.g. `25.3.0-SNAPSHOT`, or run `just deploy-snapshot-github 25.3.0-SNAPSHOT [branch]`
  (requires the GitHub CLI, default: current branch as pushed). No tag is needed.
  GitHub only offers manual runs of workflows that exist on the default branch.

### One-time setup
1. Enable snapshots for the namespace `io.github.theborakompanioni` on https://central.sonatype.com/publishing/namespaces
   ("Enable SNAPSHOTs").
2. Generate a Central Portal user token, see https://central.sonatype.org/publish/generate-portal-token/
3. Create a signing key dedicated to CI and publish its public key. It must be a primary key without subkeys: Maven Central
   does not support signatures of subkeys, see https://central.sonatype.org/publish/requirements/gpg/
   ```sh
   gpg --quick-generate-key "<name> (CI signing) <email>" rsa4096 sign 5y
   gpg --keyserver keyserver.ubuntu.com --send-keys <FINGERPRINT>
   ```
4. Create the environment `maven-central` ("Settings" → "Environments") with yourself as required reviewer,
   restrict it to deployment from tags and selected branches, and add these environment secrets:
   - `MAVEN_CENTRAL_USERNAME`: username of the Portal user token
   - `MAVEN_CENTRAL_TOKEN`: password of the Portal user token
   - `SIGNING_KEY`: the ascii-armored private signing key (`gpg --armor --export-secret-keys <FINGERPRINT>`)
   - `SIGNING_PASSWORD`: the passphrase of the signing key

   Create the environment before pushing a release tag: GitHub creates a missing one without any protection rules.


## Locally
Deploy a snapshot:
```sh
./gradlew --no-parallel --no-configuration-cache -Prelease.version=25.3.0-SNAPSHOT -PjavadocEnabled \
    clean assemble \
    publishNebulaPublicationToStagingDeployRepository \
    jreleaserDeploy
```

Deploy a release (notice param `signing.password`):
```sh
./gradlew --no-parallel --no-configuration-cache -Prelease.version=25.3.0 -PjavadocEnabled \
    clean assemble \
    sign -Psigning.password=secret \
    publishNebulaPublicationToStagingDeployRepository \
    jreleaserDeploy
```

Add `--dryrun` to `jreleaserDeploy` to check a deployment without uploading anything (missing signatures are not detected).

For signing with a local keyring, in your local `~/.gradle/gradle.properties` you need
```properties
signing.keyId=ABCDEF01
#signing.password=secret - must be provided via command line
signing.secretKeyRingFile=/home/user/.gnupg/secring.gpg
```
Alternatively, pass an ascii-armored key in memory with `-PsigningKey` and `-PsigningPassword`,
e.g. via env variables `ORG_GRADLE_PROJECT_signingKey` etc. (see `publish.gradle`).

In your local `~/.jreleaser/config.properties` you need
```properties
JRELEASER_MAVENCENTRAL_USERNAME=<token username>
JRELEASER_MAVENCENTRAL_TOKEN=<token password>
JRELEASER_NEXUS2_USERNAME=<token username>
JRELEASER_NEXUS2_PASSWORD=<token password>
```
No GitHub token is required: JReleaser neither creates tags nor GitHub releases.

Shortcuts:
- `just deploy-snapshot 25.3.0-SNAPSHOT`: deploy a snapshot
- `just deploy-dry-run <version> [gradle args]`: verify a deployment without uploading anything. Artifacts are only
  signed if signing is configured, so pass e.g. `-Psigning.password="$SIGNING_PASSWORD"` (read it with
  `read -rs SIGNING_PASSWORD` to keep it out of the shell history) to include signing in a release check:
  Maven Central requires signatures, but neither the dry run nor JReleaser verifies them.
- `just install 25.3.0-SNAPSHOT`: install all modules into the local maven repository (`~/.m2`)


### Jitpack
Publishing on JitPack is done by creating a GitHub Release.


## Resources
- JReleaser (Docs): https://jreleaser.org/guide/latest/examples/maven/maven-central.html
- Central Publisher Portal: https://central.sonatype.com/publishing
- Publishing snapshots: https://central.sonatype.org/publish/publish-portal-snapshots/
- Signing Plugin: https://docs.gradle.org/current/userguide/signing_plugin.html#signing_plugin
- Signing in-memory keys: https://docs.gradle.org/current/userguide/signing_plugin.html#sec:in-memory-keys
- Nebula Publishing Plugin: https://github.com/nebula-plugins/nebula-publishing-plugin
- Jitpack: https://jitpack.io/docs/#publishing-on-jitpack
