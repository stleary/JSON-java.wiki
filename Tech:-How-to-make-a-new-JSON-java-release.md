JSON-Java releases are only for the purpose of checkpointing code changes for the public Maven repository. New releases do not require a fixed cadence. As long as the repository is relatively active, about every 4 months seems reasonable. Urgent fixes may require more frequent releases, but minor fixes and new features can take longer. When you decide to release a new version, here are the recommended steps to follow:

* Decide on a commit checkpoint. Usually this will be the latest commit.
* Decide on a release label. We do not use semantic versioning for several reasons. Historical Maven releases have been by date, and changing the release label format could cause mis-ordering in the Maven repository. The project is in maintenance mode - no design or major API changes are being accepted, so there are no semantics in the release sequence. Instead we use a date format: YYYYMMDD. Usually this will be the day of the release, since you have to make a file change to README to document the release (see next item).
* Update the README Release history section with the release number and title. 
* On GitHub, navigate to Releases > Draft a new release. Enter the release label. Choose the release branch. Usually this will be the master branch. For the title, the release number will suffice. In the description, include a table in reverse chronological order of links to merged pull requests and 1-line descriptions. The top of the list should contain the latest pull request, and the bottom should contain the first pull request after the last release.
* We do not include binary files in the release. 
* Create a corresponding tag in the JSON-Java-unit-tests project. Give it the same tag version (YYYYMMDD). The title should read, "Unit tests for JSON-Java release yymmdd". The description should reference a link back to the json java release. You can call it checkpointing, or list the changes, as you wish. Clone and build, just in case.
* Publish the release.
* Inform the person responsible for the Maven repository to add a new release. Currently that is bgehrels. Create a new issue titled, "Maven release needed for yyyymmdd" and ask for a repo release. Close the issue when the release is complet  ed.

@BGehrels is responsible for creating new Maven repository releases.

For more information, see [https://help.github.com/articles/creating-releases/](https://help.github.com/articles/creating-releases/)



New steps, to be integrated into the preceding steps soon. 
With main and test in the same project, just create a single JSON-Java release.

The project is hosted by Sonatype and published to the Maven Central repository.

**One time task**
* Start here: [https://central.sonatype.org/pages/ossrh-guide.html](https://central.sonatype.org/pages/ossrh-guide.html)
* Create an account to open a Jira case. This account will be the same one you will use to deploy new releases to Maven Central. 
* When claiming the org.json namespace, mention the current owner by sonatype username in the JIRA ticket, and send the owner an email with the ticket number. After the previous owner approves, they will handover the project. 

On your local machine, create a file ~/m2/settings.xml with these contents:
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

Open a bash shell and execute this script (I just typed the commands manually in a bash shell): 
./package.sh

The main part is to execute this from the dist directory. If successful, your project will be deployed to maven central.
````
mvn clean deploy
````

View the new release here:

[https://oss.sonatype.org](https://oss.sonatype.org)

Search for group: org.json artifact: json
You need to do one more action: Release. Bring up your project, the release button will be at top of page,
just click and wait about 10 minutes.

