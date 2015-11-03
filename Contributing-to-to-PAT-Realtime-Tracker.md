Hello! This page is for developers wanting to contribute to the code.

# Pre-Contribution

Everyone must read the [LICENSE](https://github.com/rectangle-dbmi/Realtime-Port-Authority/blob/master/LICENSE) before deciding to contribute to the code.

In addition, incoming contributers should contact one of [us](https://github.com/orgs/rectangle-dbmi/teams/core) before contributing to the project so we can add you to the team!

# Requirements

After you have been given permission, you must have these things:

1. [Port Authority TrueTime API Key](http://www.portauthority.org/paac/CompanyInfoProjects/DeveloperResources.aspx)
    * requires a Port Authority TrueTime Account
    * Must be placed in [line 19 of /gradle.properties](https://github.com/rectangle-dbmi/Realtime-Port-Authority/blob/master/gradle.properties#L19)
2. Debug and Production Authorization Keys for Google Maps - obtained at the [Google Console Developer site](https://console.developers.google.com)
    * Debug Key must be placed in /app/src/debug/res/values/google_maps_api.xml
    * Production Key must be placed in /app/src/release/res/values/google_maps_api.xml
3. a hidden class which must be copied to /app/src/main/java/rectangledbmi/com/pittsburghrealtimetracker/hidden$
