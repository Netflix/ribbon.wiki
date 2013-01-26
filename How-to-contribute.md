This document provides information on how to contribute to Archaius.

h2. Report an issue

You can report bugs/suggestions using the following URL

https://github.com/Netflix/archaius/issues

h2. Fork and get the source

You should first fork the Ribbon project to your own account 

h2. Build

Ribbon uses Gradle for build

h3. Build with Gradle

Once you have cloned the repo and checked out the master branch, you can use the following command to build from your working directory:

<pre><code>
./gradlew clean build
</code></pre>

The following directory contains built artifacts and different reports/test results.

<pre><code>
ribbon-<subproject>/build
</code></pre>
