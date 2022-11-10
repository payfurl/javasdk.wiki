Welcome to the PayFURL Java SDK wiki!

### How to publish

https://central.sonatype.org/publish/publish-maven/#deployment

### Prerequisites
1. Install Java (min v.8). Coretto from Amazon works fine.
2. Install Maven and make sure that it is accessible from Git Bash via `mvn` command.
3. Execute the following commands to publish Java SDK manually.

```shell
export SONATYPE_USERNAME=david_payfurl
export SONATYPE_PASSWORD='TAKE_PASSWORD_FROM_1PASSWORD'

export GPG_EXECUTABLE=gpg
export GPG_PASSPHRASE=Passw0rd

mvn clean deploy --settings /C/PayFURL/javasdk/maven/conf/settings.xml
```