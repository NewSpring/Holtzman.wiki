To build Holtzman for native devices, we use the [launch](https://github.com/NewSpring/meteor-launch) tool. It is documented in depth [here](http://newspring.github.io/meteor-launch/), but we will just go over the information pertinent to Holtzman in this wiki.

Whether you are building for alpha, beta, or production, all of the following steps will be the same, even though the variables may change.

### 1. Clean Up Environment

To ensure a clean build containing the code that you want, clean up your environment prior to doing a build.

```bash
rm -rf .meteor/local
rm -rf .build
```

### 2. Meteor Settings

Make sure you have the proper Meteor settings located at `.meteor/settings.json`. These settings are available in our private settings repo.

Some things to look out for, though not the exhaustive list of settings, are:

1. Correct Google Analytics code
2. Correct Heighliner url
3. Private and public Rock tokens
4. Environment specific settings (Hockey, Lookback, etc.)
