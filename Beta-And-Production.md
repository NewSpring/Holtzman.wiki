Beta and production apps are distributed through the Google Play Store, and Apple App Store/TestFlight, respectively. I'm not sure what the process for Amazon beta builds will be at this time.

Launch has actions for automating both of these, although I generally prefer to do beta/production manually to ensure accuracy. Also, there are a few parts of the submission process that haven't been automated yet. I will mention both here.

## launch

#### Apple App Store

After doing a build, and updating the server, you can upload to test flight by running:

```bash
launch testflight
```

#### Google Play

Launch supports an action for uploading to Google Play, but currently it is hard coded to go to the Alpha channel. If you want to use it, you can always adjust which channel the version is in from the Google Play Dashboard. There's also an open issue for supporting all three Google Play channels in the future:

https://github.com/NewSpring/meteor-launch/issues/56

The command is this:

```bash
launch playstore
```

For information about generating an API token for this to work, see:

http://newspring.github.io/meteor-launch/actions/playstore/

## Manual

#### Apple App Store

After doing a build, and updating the server, open the Xcode project generated.

1. Click on "NewSpring" in the left panel
2. Click on "General" in the top nav bar
3. Ensure "Display Name" is NewSpring
4. Ensure "Bundle Identifier" is cc.newspring.newspringapp (or com.subsplashstudio31.NewSpring-Church for production)
5. Ensure version and build numbers are correct
6. "Automatically manage signing" should be unchecked
7. Signing Debug and Signing Release should be "DIST: [bundle Identifier]"
8. Click "Capabilities" in top nav bar
9. Ensure Associated Domains is on
10. Ensure all supported sites are listed as domains (applinks:newspring.cc, etc)
11. Click "Info" in top nav bar
12. Each of these should have a description like "Profile Picture Upload":
  - Privacy - Camera Usage Description
  - Privacy - Photo Library Usage Description
  - Privacy - Location When In Use Usage Description
13. Next to the Play and Stop button of Xcode, ensure "Newspring -> Generic iOS Device" is selected
14. Click "Produce -> Archive" from the system nav bar
15. When done, the Organizer should open in a new window, or you can select it from the "Window" dropdown in the system toolbar
16. Click on the archive just generated
17. Click "Upload to App Store"
18. Select "NewSpring Church" as the development team
19. Click "Upload"

From here, you can use the iTunes Connect interface to distribute the app for internal testing, external testing, or submit a new version for review.

#### Google Play Store

After doing a build, updating the server, and running the launch prepare command, you should have two APKs located in `.build/android`. To release these in the beta or production channels of the play store:

1. Navigate to Google Play Store Dev Console
2. Click "APK" in the left toolbar
3. Click "Production" or "Beta Testing"
4. Click "Upload new APK" and upload both APKs
5. Deactivate any existing APKs in that channel
6. Click "Publish Now"
