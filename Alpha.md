Our alpha app builds currently use the [Hockey](https://hockeyapp.net) service to deploy to devices. Launch provides a way to automate this.

### Hockey

After doing a build,

```bash
launch hockey
```

...then you can sign in to Hockey and send out the new build with release notes for both iOS and Android. Hockey is also available on Kindle's, with no extra configuration necessary.

*NOTE*

Since Crosswalk generates two APKs, launch uploads both to Hockey. Users will only be able to install one or the other, and I think generally it's the ending in "4", not "2".
