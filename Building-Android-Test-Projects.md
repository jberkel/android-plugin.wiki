# Building Android Test Projects
## Under construction (please feel free to fix this up)
Put your Android test code in {project dir}/tests/src/main/(scala, java, AndroidManifest.xml, assets, res, etc.)  To build the tests, use ```sbt tests/android:package-debug```

To avoid a circular dependency error like this, follow the below instructions:

```
sbt tests/android:package-debug
[info] Updating {file:/D:/Workspace/my-project/}tests...
[error] a module is not authorized to depend on itself: my-project#my-project_2.9.0-1;0.1
```

If you actually want to use a test project and run tests, thanks to [this thread](https://groups.google.com/d/msg/scala-on-android/L8koGAyM0fU/xCh3bCryBLUJ), I learned that you can just change the name of the test project like this:

```
 settings = General.settings ++ AndroidTest.androidSettings ++ Seq(
      name := "MyScalaProjectTest", 
      ...
  ) dependsOn main```
