## ProGuard optimizations

The plugin allows to run ProGuard optimizations on your classes. This
might improve the performance of your application dramatically, but also
break it easily. By default, the application is only shrinked by ProGuard,
but not optimized.

If you want to apply optimizations, you specify ProGuard
optimization options in your project like this:

```scala
  lazy val someOptimizedProject = Project(
    id = ...,
    ...
    settings = ... ++ inConfig(Android)(
        proguardOptimizations := Seq(
          "-optimizationpasses 8",
          "-dontpreverify",
          "-allowaccessmodification",
          "-optimizations !code/simplification/arithmetic"
        )
    )
  )
```

Please note that you will receive even more warnings from ProGuard
and dex when you apply optimizations.
