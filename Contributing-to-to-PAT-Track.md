Hello! This page is for developers wanting to contribute to the code.

# Pre-Contribution

Everyone must read the [LICENSE](https://github.com/rectangle-dbmi/Realtime-Port-Authority/blob/default/LICENSE) before deciding to contribute to the code.

In addition, incoming contributers should contact one of [us](https://github.com/orgs/rectangle-dbmi/teams/core) before contributing to the project so we can add you to the team!

In addition, if you want to directly communicate with us, please notify [us](https://github.com/orgs/rectangle-dbmi/teams/core) and we'll give you an invite to join our [Slack Channel](https://rectanglel.slack.com).

# Instructions

After you have been given permission, you must have the following:

1. Retrieve API Keys and set them in `</path/to/repo/root>/secrets.properties`.... see [secrets.example.properties](https://github.com/rectangle-dbmi/Realtime-Port-Authority/blob/default/secrets.example.properties) as a template
    1. **NOTE:** Make sure to store these keys securely as `secrets.properties` may be deleted by git automatically as you change branches
    2. [Port Authority TrueTime API Key](http://www.portauthority.org/paac/CompanyInfoProjects/DeveloperResources.aspx)
        1. requires a Port Authority TrueTime Account
        2. `pat_api` in `secrets.properties`
    3. [Google Maps API Debug and Release Keys](https://developers.google.com/maps/documentation/android-api/signup)
        1. Debug Key -> `google_maps_api_debug` in `secrets.properties`
        2. Release Key -> `google_maps_api_release` in `secrets.properties`
    4. **For older contributors:** You must delete your old Google Maps res values... Locations:
        1. `/app/src/debug/res/values/google_maps_api.xml` -> Debug Key
        2. `/app/src/release/res/values/google_maps_api.xml`-> Release Key
2. install [Android Studio](https://developer.android.com/sdk/index.html)
3. install [Oracle Java JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) -> Linux users, please use a package instead to install it
4. Install From the Android SDK using Android Studio
    1. Android SDKs from API 16 to present
    2. All Google Support libraries
    3. Latest Google Play Services
5. Open the Project as an "Existing Project"... You must follow the instructions below; otherwise, Android Studio won't open the project correctly
    1. File -> Open
    2. go to repo root
    3. open it using the repo's `settings.gradle`

# Contribution Guideline

There are two release branches, and the rest are considered code branches, where code is updated to. All code that will be put into the [default](https://github.com/rectangle-dbmi/Realtime-Port-Authority/tree/default) branch.

## Pushing Your Code to the App

It is in best practice that changes to the app from a fork should be in its own feature branch.
* for outside contributors, make changes on your own fork then make a pull request
* New code should be branched from the [default branch](https://github.com/rectangle-dbmi/Realtime-Port-Authority/tree/default); otherwise, we will reject everything from the pull request.
* Feature branches should stay up to date (merged) with the latest from the latest [default branch](https://github.com/rectangle-dbmi/Realtime-Port-Authority/tree/default) pull.
* Code that is ready, as in considered to be at least in beta and has been merged with the [default branch](https://github.com/rectangle-dbmi/Realtime-Port-Authority/tree/default), should be pull requested into the [default branch](https://github.com/rectangle-dbmi/Realtime-Port-Authority/tree/default).
* Code must be approved to be merged into the [default branch](https://github.com/rectangle-dbmi/Realtime-Port-Authority/tree/default) with a comment confirmation to merge the feature.
* When the feature is done, it is recommended to close the branch.

## [Default Branch](https://github.com/rectangle-dbmi/Realtime-Port-Authority/tree/default) Guidelines

* Never make pull requests from your fork's default branch.
* All features must be branched from here.
* All code from features will be...
    1. At least in the beta stage
    2. Must be pull requested
    3. Must be approved from the pull request
* After the above is met, the changes must be merged.

From here, when a release is ready, code will be built and then merged into the [real_beta branch](https://github.com/rectangle-dbmi/Realtime-Port-Authority/tree/real_beta).

## Release Branch Guidelines

Release branches are for Play Store releases.

1. [master](https://github.com/rectangle-dbmi/Realtime-Port-Authority/tree/master) - This has the main code for release and perfectly stable versions of the app.
2. tags -> as of 5.0, we will be using tags based on the master branch for releases.