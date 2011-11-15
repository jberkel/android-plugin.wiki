# Getting started

The basic requirements are obviously [sbt][] (0.11.1+) and the
[Android SDK][] (`brew install sbt android-sdk` when using
[homebrew][] on OSX).

Using a [giter8][] template is the easiest way to create a new
project that uses the plugin. If you don't have giter8 installed:

    $ curl https://raw.github.com/n8han/conscript/master/setup.sh | sh
    $ ~/bin/cs n8han/giter8

Now create a new project with one of the Android templates:

    $ ~/bin/g8 jberkel/android-app             # sbt 0.11.x

This will prompt you to customize a few values (press enter to accept
defaults), then create the project structure and all needed files plus
skeleton tests, specs and activities.

Since this plugin is currently not released you'll have to first build and
install it locally by performing the following as described in the "Hacking on the plugin" section.

    $ git clone git://github.com/jberkel/android-plugin.git
    $ cd android-plugin
    $ sbt publish-local

Then, to build the Android package:

    $ cd <your app name>
    $ export ANDROID_HOME=/path/to/sdk # or ANDROID_SDK_{HOME,ROOT}
    $ sbt # enter sbt's interactive mode

    > android:package-debug

To install and start the main activity in the [Android Emulator][]
(must already be running):

    > android:start-emulator

To build a signed package for release into the Marketplace:

    > android:prepare-market

##Launching the emulator from sbt

A developer can now fire up the Android Emulator from the sbt terminal
(hint: you can get a list of all avds with tab completion)

    > android:emulator-start <my_avd>

To list all devices or emulators

    > android:list-devices

To stop the emulator:

    > android:emulator-stop

[sbt]: https://github.com/harrah/xsbt/wiki
[giter8]: https://github.com/n8han/giter8#readme
[homebrew]: http://mxcl.github.com/homebrew/
[Android SDK]: http://developer.android.com/sdk/index.html
[Android emulator]: http://developer.android.com/guide/developing/tools/emulator.html
