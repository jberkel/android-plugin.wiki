# DDMS integration

### Getting screenshots

In the sbt console run:

    > android:screenshot-emulator

or

    > android:screenshot-device

The screenshots will be written to `emulator.png` / `device.png` in the project
root directory.

### Fetch hprof memory dumps

    > android:hprof-emulator
    > android:hprof-device
