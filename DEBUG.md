## Lemminx in LTI

1. Start with https://github.com/OpenLiberty/liberty-tools-intellij/blob/main/DEVELOPING.md#developing-liberty-tools-for-intellij-idea
2. Change versions to consume LCLS snapshot: https://github.com/OpenLiberty/liberty-tools-intellij/blob/main/DEVELOPING.md#build-liberty-config-language-server-locally
3. In https://github.com/OpenLiberty/liberty-tools-intellij/blob/main/DEVELOPING.md#debugging-lemminx-language-server since we are editing the source we can use whatever parms we want to. (suspend=y|n).
4. Now we can do an Eclipse debugger connection to Lemminx, e.g. at 1054 as suggested.