This guide explains how to build, deploy, and contribute to the Ground web and
Android apps. This includes building both apps from source code hosted on
GitHub, as well as setting up and deploying to your own Firebase project.

## First-time setup

### Requirements

To build Ground from source code you'll need:

- A computer running macOS, Linux, or Windows.
- A [Google Cloud Billing account](https://cloud.google.com/billing/docs/how-to/manage-billing-account)

### Set up your environment

Install the following software packages by clicking each link and following the
instructions found there:

- [git](https://www.git-scm.com/downloads)
- [nvm](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating)
- [JDK 21](https://www.oracle.com/it/java/technologies/downloads/#java21) or equivalent
- [Android Studio](https://developer.android.com/studio)

**_Note for Window users:_** Commands in this guide only work with the command-line Git Bash. Git Bash is included with Git for Windows.

Install Node 22 and set as default by running the following in a terminal:

```bash
nvm install 22
nvm alias default 22
```

### Get the source code

To keep your work organized, create a directory to hold the Ground source code
and your work, for example:

```bash
mkdir ~/ground
```

If you use a different path, use it instead of `~/ground` in the examples which follow.

Then clone the source code from GitHub to that directory by running:

```bash
git clone https://github.com/google/ground-platform.git
git clone https://github.com/google/ground-android.git
```

### Create Android Studio project

1. Open Android Studio
1. In the welcome screen, click **Open**
1. Select `~/ground/ground-android`
1. When prompted, click **Trust Project**

## Run locally (optional)

Follow steps in this section to quickly test Ground without setting up a Firebase project. If you want to deploy to your own dev or prod Firebase project without first testing locally, you can skip this section.

### Run the web app locally

`cd` into the `ground-platform` repo and follow instructions in [README.md](https://github.com/google/ground-platform/blob/master/README.md).

### Run the Android app locally

To run Ground in an Android emulator using the Firebase emulators started above:

1. [Create an AVD](/studio/run/managing-avds#createavd), selecting an image with
   Play Services, as indicated by the "Play" icon next to the image.
1. Wait for Gradle sync to complete if it hasn't already finished.
1. In the top menu, click **Build > Select Build Variant…**
1. Under the Build Variants panel, change the **Active Build Variant** for
   :ground to **localDebug**. The active variant for :sharedTest will change
   automatically to match.
1. In the top menu, click **Run > Run ‘ground'**. Alternatively, you can click
   the "Run toolbar" button, or press ^R.

## Build and deploy to Firebase

### Set up a Firebase project

In order to build and deploy Ground for production use, or to perform end-to-end
testing during development, you need to have a
[Firebase](https://firebase.google.com/) project with an active
[Cloud Billing
Account](https://cloud.google.com/billing/docs/how-to/manage-billing-account).
Specifically, Ground relies on several Firebase services to function: [Cloud
Firestore](https://firebase.google.com/docs/firestore), [Security
Rules](https://firebase.google.com/docs/rules), [Cloud
Functions](https://firebase.google.com/docs/functions),
[Authentication](https://firebase.google.com/docs/auth), access to
[Cloud Storage](https://firebase.google.com/docs/storage), and
[Crashlytics](https://firebase.google.com/docs/crashlytics).

Even if you already have an existing Google Cloud or Firebase project, we
recommend creating new Firebase projects for your organization's development and
production instances of Ground.

#### Create a Firebase project

1. Log in to your Firebase account at [https://console.firebase.google.com/](https://console.firebase.google.com/).
1. Click **Create a project**.
1. Enter a human-readable project name, for example "Ground - Acme Corp", accept the Terms and click **Continue**.
1. Make sure that Enable Google Analytics for this project is selected and click **Continue**.
1. Create or select an Analytics account, accept the terms, and click **Create project**.

#### Modify the Firebase billing plan

By default, Firebase projects use the free _Spark_ plan. However, Ground
requires services which are not included in the _Spark_ plan. As such, Ground
only works on Firebase projects which use the pay-as-you-go _Blaze_ plan. For
more on free quota and paid usage, see [Firebase
Pricing](https://firebase.google.com/pricing).

To switch to the Blaze plan:

1. From the left nav on the Firebase project page, click the gear icon next to
   _Project Overview_ and select **Usage and billing**.
1. Select the **Details & settings** tab.
1. Click **Modify plan**.
1. Under _Blaze Pay as you go_, click **Select plan**.
1. Click **Purchase**.
1. Click **Set a budget alert**, enter an amount, and click **Set budget
   alert**.

#### Create a Firestore database

Cloud Firestore is used for storing Ground user data. To create a database:

1. From the left nav on the Firebase project page, select **Build > Firestore Database**.
1. Click **Create database**.
1. Leave Database ID as it is, select a _Location_ and click **Next**.\
   _For more information about selecting a location, see
   [Location considerations](https://cloud.google.com/storage/docs/locations#considerations)_.
1. Select **Start in production mode** and click **Create**.

#### Create a Cloud Storage bucket

Cloud Storage is used for storing Ground user media and offline imagery. To
create a storage bucket:

1. From the left nav on the Firebase project page, select **Build > Storage**.
1. Click **Get started**.
1. Select a _Location_ and click **Continue**.\
   _For more information about selecting a location, see
   [Location considerations](https://cloud.google.com/storage/docs/locations#considerations)_.
1. Select **Start in production mode** and click **Create**.

#### Enable Google sign-in

Ground relies on Firebase for its "Sign in with Google" functionality. To enable
Google sign-in, complete the following steps:

1. From the left nav on the Firebase project page, select **Build > Authentication**.
1. Click **Get started**.
1. In the _Sign-in providers_ list, select **Google**.
1. Click the **Enable** toggle switch.
1. Enter a public-facing project name, which will appear on the sign-in dialog, for
   example "Ground - Acme Corporation".
1. Select an email address for sign-in-related issues.
1. Click **Save**.

#### Add another project owner (optional)

If you'd like to allow someone else to be able to administer and modify the
Firebase project, grant them "owner" access by completing the following steps:

1. From the left nav on the Firebase project page, click the settings gear next
   to _Project Overview_ and select **Users and permissions**.
1. Click **Add member**.
1. Enter the email address of the person you would like to add as a project
   owner.
1. From the _Role(s)_ list, select **Owner**.
1. Click **Add member**.

Note: This step has no effect on who has access to Ground via the web and
Android apps. Firebase permissions only control who can administer the backend
via the Firebase console and command-line tools.

#### Install the Resize Images Extension

Ground uses the Resize Images Firebase extension to automatically generate
thumbnails of photos uploaded by data collectors. To install it, complete the
following steps:

1. From the left nav on the Firebase project page, click **Build > Extensions**.
1. Click **Explore Extensions** and look for Resize Images.
1. Click **Install in Firebase Console**.
1. Select the correct Firebase instance.
1. Click **Next**.
1. Click **Fire Storage Enable**, then **Next**, then **Done**.
1. Click Artifact Registry Enable.
1. Click **Next**.
1. Click **Next**.
1. In the _Configure extension_ section, specify the following values exactly as
   shown here:

   - _Size of reduced images_: **200x200**
   - _Deletion of original file_: **Don't delete**
   - _Paths that contain images you want to resize (Optional)_: **/user-media**
   - _Convert image to preferred types_: **original**
   - _Backfill existing images_: **No**
   - Deselect **Enable events**

1. Click **Install extension**

#### Register the web app

In order for the Ground web app to access Firebase services, you must first add
it to your Firebase project. To add the web app, complete the following steps:

1. From the left nav on the Firebase project page, click **Project Overview**.
1. Under _Get started by adding Firebase to your app_, click the web icon (</>).
1. In the _App nickname_ field, enter a human-readable nickname for the web app,
   for example "Ground - Acme Corp".
1. Check the **Also set up Firebase Hosting for this app** box.
1. Click **Register app**.
1. Click **Next**.
1. Click **Next**.
1. Click **Continue to console**.
1. From the left nav on the Firebase project page, click the settings gear next
   to _Project Overview_ and select **Config**.
1. In the _Your apps_ section, scroll down to the web app you created.
1. In the _SDK setup and configuration_ section, select **Config**.
1. Copy the `firebaseConfig` object from the code snippet.
1. Update the Firebase keys in the appropriate environment file:
   - **Dev/staging environment**: paste the config into
     `web/src/environments/environment.staging.ts`, replacing the existing
     `firebaseConfig` value. Dev keys for the core team's staging environment
     are already provided in this repo, but **must be replaced with your own
     keys in forks**.
   - **Production environment**: paste the config into
     `web/src/environments/environment.production.ts`, replacing the existing
     placeholder values.

#### Register the Android app

Like with the configuration for the web app described in the previous section,
you must also add the Ground Android app to your Firebase project.

Each Android build is signed with a key which needs to be registered with
Firebase. A debug key is generated automatically the first time you build an app
in Android studio. If this is your first time building an Android app, run the
following to generate a new debug build key if one doesn't already exist:

```bash
cd ~/.android
[ ! -e debug.keystore ] && keytool -genkey -v -keystore debug.keystore -storepass android -alias \
  androiddebugkey -keypass android -keyalg RSA -keysize 2048 -validity 10000 \
  -dname "C=US, O=Android, CN=Android Debug"
```

Once you have the key for your app, add it to Firebase:

1. From the left nav on the Firebase project page, click **Project Overview**.
1. Under _Get started by adding Firebase to your app_, click the Android icon.\
   If you're using an existing project, the icon will appear at the top of the
   page directly under the Firebase project.
1. Under _Register app_, enter the following values:
1. _Android package name_: **com.google.android.ground**
1. _App nickname_: Enter any nickname you want
1. _Debug signing certificate SHA-1_: still in the `~/.android` directory, run
   the following command the display your debug key's fingerprint:

```bash
keytool -list -v -keystore debug.keystore -alias androiddebugkey -storepass android -keypass android
```

Copy and paste SHA-1 certificate fingerprint in the resulting output, then:

1. Click **Register app**
1. Click **Download google-services.json** and select the
   `~/ground/ground-android/app/src/debug/dev` directory
1. Click **Next**
1. Click **Next**
1. Click **Continue to console**

Create a file named `secrets.properties` in the root of the project with the following contents:

```
MAPS_API_KEY=<Your Maps SDK API key>
```

You can find the Maps SDK key for your Firebase project at 
http://console.cloud.google.com/google/maps-apis/credentials under 
"Android key (auto created by Firebase)".

#### Enable Google Maps APIs

The Android and web apps for Ground use the Google Maps SDK for Android and
Google Maps JavaScript API, respectively. Enable them in the Google Cloud
Console by completing the following steps:

1. Go to the Google Cloud Console at [http://console.cloud.google.com].
1. IMPORTANT! If the selected project is not the project you created in Firebase for
   Ground, click project name in the top menu bar and select your Ground project.
1. From the left nav, select **APIs & Services > Library**.
1. Select **Maps SDK for Android**.
1. Click **Enable**.
1. From the left nav, select **APIs & Services**.
1. In the _Additional APIs_ section, select **Maps JavaScript API**.
1. Click **Enable**.

Once you enable the API and SDK in the Cloud Console, credentials generated by
Firebase can access these services, so you don't need to take any further action
to create and use credentials in the Ground apps.

#### Grant users access to Ground

Ground uses a special collection Firebase Cloud Firestore to control which users
can sign in to the Ground apps. This passlist is a collection within the
project's Firestore database in which the IDs of the documents are the email
addresses of the users with access. To create and manage the passlist, complete
the following steps:

1. From the left nav on the Firebase project page, select **Build > Firestore
   Database**.
1. Click **Start collection**.
1. For the _Collection ID_, enter **passlist**, and click **Next**.
1. Add a user to the collection by entering the user's email address as the
   _Document ID_.\
   Optionally, you may add useful metadata or notes by adding
   field-value pairs of your choosing and click **Save**. Typical values might
   include "addedBy", "reason", "org", etc.

Note: If you would like to add all email addresses for a specified domain to the
passlist, you can use a [regular
expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions)
to grant access to all email addresses matching a pattern. To do this, create a
document in the passlist collection with the ID **regexp** containing a single
field, also **regexp**, the value of which contains a regular expression
matching the email address of users allowed to access Ground. For example, to
add all users for the @example.com domain, you would enter .**\*@example[.]com**
as the value of the regexp field in the regexp document.

### Build and deploy

#### Build and deploy the web app and backend

Navigate back to your the `ground-platform` repo clone:

```bash
cd ~/ground/ground-platform
```

If you haven't already done so when running the app locally, install dependencies:

```bash
pnpm install
```

You may then build and deploy the web app, Cloud Functions, and other Ground Firebase
services. First, sign into Firebase:

```bash
npx firebase login
```

Then deploy to your **dev/staging** project:

```bash
nx run deploy:staging
```

Or deploy to your **production** project (after updating `firebaseConfig` in
`web/src/environments/environment.production.ts` and setting your project ID in
`package.json`):

```bash
nx run deploy:production
```

Once the deployment is complete, the Ground web app will be accessible at
https://`<project-id>`.web.app

**Note**: We recommend creating and maintaining separate Firebase projects for your dev and prod environments.

#### Android app

1. Open your Ground project in Android Studio.
1. Wait for Gradle sync to complete if it hasn't already finished.
1. In the top menu, click **Build > Select Build Variant…**
1. Under the Build Variants panel, change the **Active Build Variant** for :ground to **devDebug**. The active variant for :sharedTest will change automatically to match.
1. In the top menu, click **Run > Run ‘ground'**. Alternatively, you can click the "Run toolbar" button, or press ^R.

## Contribute

### Community contributors

This section describes special instructions for community contributors wanting to contribute Ground code.

#### Read the Code of Conduct

Help us keep the Ground project open and inclusive. Please read and follow [Google's Open Source Community Guidelines](https://opensource.google.com/conduct/) when contributing.

#### Accept the Contributor License Agreement (CLA)

Contributions to this project must be accompanied by a Contributor License Agreement. You (or your employer) retain the copyright to your contribution; this agreement gives us permission to use and redistribute your contributions as part of the project. Head over to <https://cla.developers.google.com/> to see your current agreements on file or to sign a new one.

You generally only need to submit a CLA once, so if you've already submitted one (even if it was for a different project), you probably don't need to do it again.

#### Fork the repo(s)

As a community contributor, you must push code changes to your own fork of the main "upstream" repo before it can be accepted. To fork the repo(s), complete the following steps::

1. Fork [google/ground-platform](https://github.com/google/ground-platform/fork) and/or [google/ground-android](https://github.com/google/ground-android/fork), depending on whether you will be making changes to the web and/or Android apps, respectively.
1. Update your local clones set up earlier in this guide to point to your new fork. For web, Cloud Functions, and other hosted components:

```bash
cd ~/ground/ground-platform
git remote rename origin upstream
git remote add origin https://github.com/<user>/ground-platform.git
```

For Android:

```bash
cd ~/ground/ground-android
git remote rename origin upstream
git remote add origin https://github.com/<user>/ground-android.git
```

Where `<user>` is your GitHub username.

You can now pull the latest upstream changes into your local clone with `git pull upstream master`, or push and pull from your own fork with `git push` and `git pull`, respectively.

### Developer workflow

#### Claim an issue

Before you begin work on a change, comment on one of the open issues in [github.com/google/ground-platform/issues](https://github.com/google/ground-platform/issues) or [github.com/google/ground-android/issues](https://github.com/google/ground-android/issues) expressing your interest. If an issue does not already exist for the fix you had in mind, you can also createone at [github.com/google/ground-platform/issues/new](https://github.com/google/ground-platform/issues/new) and [github.com/google/ground-android/issues/new](github.com/google/ground-android/issues/new).

#### Create a branch

Before you begin making code changes, create a branch for the change you're about to make. First, make sure you have the latest commits in your local clone:

**Maintainers**: Omit "upstream master".

Next, create a branch with names of the form `<user>/<issue-no>/<short-desc>`. For example:

```bash
git checkout -b user/1234/fix-save-button
```

#### Writing and testing code

Write your changes locally, committing them to the new branch with brief, meaningful commit messages. Before submitting code for review, be sure you've manually tested your change, and that all tests and checks are passing.

##### Android

To run tests in Android Studio, right-click the `ground-android/app` folder in the Project pane and click "Run 'All tests'".

##### Web and Backend

If you plan to edit the web or backend source code, you should also install:

- [Visual Studio Code](https://code.visualstudio.com/download)
- [Prettier Code Formatter VSCode extension](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

#### Create a pull request

You're now ready to submit your first change. All changes require review and approval by at least one maintainer, including those submitted by maintainers themselve. We use GitHub pull requests for this purpose.

When creating a new pull request, be sure to replace template fields, especially the PR title and `Fixes #<issue no>` field in the comment field.

For more information about creating pull requests, see <https://help.github.com/articles/creating-a-pull-request/>. To learn more about referencing issues in your pull request or commit messages, see <https://help.github.com/articles/closing-issues-using-keywords/>.

#### Creating new issues

When filing new issues, be sure to fill out any fields included in the templates. In addition, add the following project fields:

**Size**:

XS = < 1 day

S = about 1 day

M = about 3-5 days

L = about 5-8 days

XL = 10 days or more

## Troubleshooting

#### User can't sign in to the Ground web or mobile app

Make sure that you've added the user to the passlist as described above and that the user is using the same email address that's in the passlist to log in to the app. Ensure capitalization and punctuation exactly match the format used by the user to log in. Ensure capitalization and punctuation exactly match the format used by the user to log in.

#### Users don't see my survey in the Android app

Make sure you've shared your Ground survey with data collectors via the web app.
