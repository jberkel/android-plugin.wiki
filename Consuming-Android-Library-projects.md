Add your apklib dependencies like so:

```scala
resolvers += "ActionBarSherlock snapshots" at  "http://r.jakewharton.com/maven/snapshot/"

libraryDependencies ++= Seq(
    "com.actionbarsherlock" % "library" % "4.0.0-SNAPSHOT" artifacts(Artifact("library", "apklib", "apklib")),
    "android" % "compatibility-v4" % "r3-SNAPSHOT"
)
```

Apklibs will then be automatically downloaded and extracted to `target/scala-2.x.y`.

See https://gist.github.com/1709186/ for a sample project.