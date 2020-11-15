JSON-Java releases are only for the purpose of checkpointing code changes for the public Maven repository. New releases do not require a fixed cadence. As long as the repository is relatively active, about every 4-6 months seems reasonable. Urgent fixes may require more frequent releases, but minor fixes and new features can wait. When you decide to release a new version, here are the steps to follow:

* Decide on a commit checkpoint. Usually, this will be the latest commit.
* Decide on a release label. We do not use semantic versioning for several reasons. Historical Maven releases have been by date, and changing the release label format could cause misordering in the Maven repository. The project is in maintenance mode - no design or major API changes are being accepted, so there is no need for major/minor or other release sequences. Instead, we use a simple date format: YYYYMMDD, which is the date of the release.
* Update the README Release history section with the release number and title.
* On GitHub, navigate to Releases > Draft a new release. Enter the release label. Choose the release branch. Usually, this will be the master branch. For the title, the release number will suffice. In the description, include a table in reverse chronological order of links to merged pull requests and 1-line descriptions. The top of the list should contain the latest pull request, and the bottom should contain the first pull request after the last release.

For more information about GitHub releases, see [https://help.github.com/articles/creating-releases/](https://help.github.com/articles/creating-releases/)

We also publish new releases to the Maven repository. The Maven JSON-Java project is hosted by Sonatype and published to the Maven Central repository.

**One time task to be done by the person responsible for Maven releases**
* Start here: [https://central.sonatype.org/pages/ossrh-guide.html](https://central.sonatype.org/pages/ossrh-guide.html)
* Create an account to open a Jira case. This account will be the same one you will use to deploy new releases to Maven Central. 
* When claiming the org.json namespace, mention the current owner by sonatype username in the JIRA ticket, and send the owner an email with the ticket number. After the previous owner approves, they will handover the project. 

On your local machine, open a bash shell. 
Create ~/m2/settings.xml with these contents:
````
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.1.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.1.0 http://maven.apache.org/xsd/settings-1.1.0.xsd">
  <servers>
    <server>
      <id>ossrh</id>
      <username>yourSonatypeUsername</username>
      <password>yourSonatypePassword</password>
    </server>
  </servers>
</settings>
````

CD to the JSON-Java local repository and execute something like this script from [https://github.com/BGehrels/JSON-java](https://github.com/BGehrels/JSON-java). I just typed the relevant commands manually in a bash shell: 
./package.sh
````
#!/bin/bash
SRC_FOLDER=dist/src/main/java/org/json
WORKING_DIR=`pwd`

# Get the original sources from Douglas Crockfords GitHub repo
mkdir -p $SRC_FOLDER
git clone https://github.com/stleary/JSON-java.git $SRC_FOLDER

echo ""
echo "The following tags exist in the repository:"
cd "$SRC_FOLDER"
git tag -l

echo ""
echo "Please enter the tag name to be released"
read tagName

git checkout tags/${tagName}

# Checkout the tags from the unit test repo
cd "$WORKING_DIR"
git clone https://github.com/stleary/JSON-Java-unit-test.git tests
cd tests
git checkout tags/${tagName}

# And copy them into the build folder structure
cd "$WORKING_DIR"
mkdir -p dist/src/test
mv tests/src/test/* dist/src/test/
rm -Rf tests

# Remove the README file from the package structure
cd "$SRC_FOLDER"
rm README.md

# Add a pom.xml
# Since the tests are written in java 7 and the code itself has to be built with java 6, we du two runs here
cd "$WORKING_DIR"
cp pom.xml dist/
sed -i "s/%%VERSION%%/${tagName}/g" dist/pom.xml
sed -i "s/%%JAVAVERSION%%/1.7/g" dist/pom.xml

echo ""
echo "Please run mvn verify -Dgpg.passphrase=thepassphrase in the dist folder"
read success

# Add a pom.xml with the current date as version
cd "$WORKING_DIR"
rm dist/pom.xml
cp pom.xml dist/
sed -i "s/%%VERSION%%/${tagName}/g" dist/pom.xml
sed -i "s/%%JAVAVERSION%%/1.6/g" dist/pom.xml
rm -Rf dist/src/test

echo ""
echo "Please run mvn clean deploy -Dgpg.passphrase=thepassphrase in the dist folder"
echo "use a shell with a working gpg2 command. Hit <enter> afterwards."
read success

rm -Rf dist
````

The main part is to execute this command in the dist directory:

````
mvn clean deploy
````
If successful, your project will be deployed to maven central.

View the new release here:

[https://oss.sonatype.org](https://oss.sonatype.org)

Search for group: org.json artifact: json
You need to do one more action: Release. Bring up your project, the release button will be at top of page,
just click and wait about 10 minutes.


