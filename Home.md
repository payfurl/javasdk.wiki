Welcome to the PayFURL Java SDK wiki!

## How to publish to Nexus repository

https://central.sonatype.org/publish/publish-maven/#deployment

### Prerequisites
1. Install Java (min v.8). Coretto from Amazon works fine!!!!(https://docs.aws.amazon.com/corretto/latest/corretto-8-ug/downloads-list.html)
2. Install Maven and make sure that it is accessible from Git Bash via `mvn` command.
3. Execute the following commands to publish Java SDK manually.

```shell
export SONATYPE_USERNAME=david_payfurl
export SONATYPE_PASSWORD='TAKE_PASSWORD_FROM_1PASSWORD'

export GPG_EXECUTABLE=gpg
export GPG_PASSPHRASE=Passw0rd

# this command will publish to Nexus staging repository
mvn clean deploy --settings /C/PayFURL/javasdk/maven/conf/settings.xml
```
## Publish to Nexus repository

Publishing to Nexus repository will cause later auto-sync to Maven central. Normally, this could happen in 15 mins, however it might happen even later like in 2 days.

### Add GPG key 
⚠️*Need to do this once if publishing from local machine*

To publish to maven central, make sure to upload you GPG keys to one of the keys verifier.

If you don't have GPG keys add them
```shell
gpg --full-generate-key
```

1. Execute the following command to get the actual `pub` (public) id.

```shell
gpg --list-keys --keyid-format short
```

You'll see the following output (example below):

```shell
pub   rsa3072/1234ABCD 2022-09-07 [SC] [expires: 2043-11-06]
      
uid         [ultimate] NAME <email>
sub   rsa3072/EFGH5678 2022-09-07 [E] [expires: 2043-11-06]
```

2. You should pick `1234ABCD` part for uploading the key
3. Execute the upload command: `gpg --keyserver hkp://keyserver.ubuntu.com --send-keys 1234ABCD`

### Publish new version to Nexus release (auto-sync to Maven Central)
⚠️**Before publishing of newer version make sure to bump it in `pom.xml` file.**

To publish directly to maven central, the following command should be executed:

```shell
mvn clean deploy -P release --settings /C/PayFURL/javasdk/maven/conf/settings.xml
```