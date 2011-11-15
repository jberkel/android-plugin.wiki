# Scala Versions

The version of Scala that sbt compiles your project against is
configured in the `scalaVersion` property in the
`project/build.scala` file. You can set this to any Scala
version.

Whenever you change build versions, you'll need to run `update` again
to fetch dependencies. For more information, see the sbt documentation
on [cross-building][].

Please note that Scala 2.9.1 currently causes some problem when installing some
apks - see the Scala bug [SI-4620][] and the [discussion][SI-4620-discussion] on
the mailing list.


[cross-building]: https://github.com/harrah/xsbt/wiki/Cross-Build
[SI-4620]: https://issues.scala-lang.org/browse/SI-4620
[SI-4620-discussion]: https://groups.google.com/d/topic/scala-on-android/s33BMJbYK5M/discussion
