Add you apklib dependencies like so:

```
libraryDependencies ++= Seq(
    "com.actionbarsherlock" % "library" % "4.0.0-SNAPSHOT" artifacts(Artifact("library", "apklib", "apklib")),
    "android" % "compatibility-v4" % "r3-SNAPSHOT"
)
```

Apklibs will then be automatically downloaded and extracted to `target/scala-2.x.y`.

