These are the steps Tenseg goes through when deploying a new release of the SubCalc iOS app. These are also a decent skeleton for any iOS app deployment to the App Store.

1. Ensure that the web app is in a stable state with a versioned tag
1. Checkout the tag to the submodule so it ends up in a detached head state not tracking any live branch
1. Test everything on devices, not just simulator
1. Add appropriate release notes to the `CHANGES.md` file, though the date will be added later once the update is approved by Apple and live on the App Store
1. Make sure the app version number is a stable release version number
1. Commit the final version
1. Make a versioned tag
1. Push commit and tag to all remotes
1. Archive the app (must be set to build for `Generic iOS Device` for this option to be enabled)
1. Test the archived app on devices via ad-hoc distribution
1. Submit the app to App Store Connect from Xcode
1. Add new version in App Store Connect
1. Finalize update submission on App Store Connect
1. Submit the update