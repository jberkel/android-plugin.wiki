# Android manifest generation

If you would like your AndroidManifest.xml file to automatically inherit
versionName and versionCode from your SBT project, add the
`AndroidManifestGenerator.settings` build settings to your project.
It will look for an AndroidManifest.xml file, and add `versionName`
and `versionCode` to that template.
