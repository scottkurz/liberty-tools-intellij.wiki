## Lemminx in LTI

1. Start with https://github.com/OpenLiberty/liberty-tools-intellij/blob/main/DEVELOPING.md#developing-liberty-tools-for-intellij-idea
2. Change versions to consume LCLS snapshot: https://github.com/OpenLiberty/liberty-tools-intellij/blob/main/DEVELOPING.md#build-liberty-config-language-server-locally
3. In https://github.com/OpenLiberty/liberty-tools-intellij/blob/main/DEVELOPING.md#debugging-lemminx-language-server we only need to do step 3., editing the source, if we want to use Eclipse debugger.  WE don't need `./gradlew runIde` or anything with the IDEA debug config.
   * Also since we are editing the source we can use whatever parms we want to. (suspend=y|n).
4. Chose the install option as an End User Install: 
 >  ./gradlew buildPlugin to build an installable zip in build/distributions/liberty-tools-intellij-xxx.zip. You can install this zip in IntelliJ IDEA through Preferences > Plugins > Gear icon > Install Plugin from Disk... and select the liberty-tools-intellij-xxx.zip.