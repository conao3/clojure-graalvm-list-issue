<p align="center"><img src="docs/assets/banner.png" alt="clojure-graalvm-list-issue: A small example of a GraalVM native-image reflection error with java.io.File" width="880"></p>
<p align="center"><strong>A small example of a GraalVM native-image reflection error with java.io.File</strong></p>
<p align="center"><a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/clojure-graalvm-list-issue" alt="License"></a> <a href="https://github.com/conao3/clojure-graalvm-list-issue/stargazers"><img src="https://img.shields.io/github/stars/conao3/clojure-graalvm-list-issue?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#problem">Problem</a> | <a href="#reproducing-the-issue">Reproducing the Issue</a> | <a href="#solution">Solution</a> | <a href="#license">License</a></p>
<h1>clojure-graalvm-list-issue</h1>

A minimal reproduction case demonstrating a reflection issue when using GraalVM native-image with Clojure's `java.io.File` interop.

## Problem

When calling `.list` on a `java.io.File` object returned from an internal function, GraalVM native-image fails with a reflection error, even though the same call works fine when the `File` object is created inline.

```clojure
(defn- home-path []
  (System/getProperty "user.home"))

(defn- local-dir []
  (io/file (home-path) ".local"))

(defn -main [& _args]
  (println (seq (.list (io/file (home-path) ".local"))))  ; Works
  (println (seq (.list (local-dir)))))                     ; Fails in native-image
```

Both calls are logically equivalent, but the native binary throws:

```
Exception in thread "main" java.lang.IllegalArgumentException: No matching field found: list for class java.io.File
```

## Reproducing the Issue

```shell
# Build native binary
make build.native

# JVM execution works fine
clj -M -m graalvm-list-issue.main

# JAR execution works fine
java -jar target/graalvm-list-issue-standalone.jar

# Native binary fails on the second println
./target/graalvm-list-issue
```

## Solution

The fix was discussed in the Clojurians Slack community:

![Solution from Clojurians Slack](https://github.com/user-attachments/assets/20c917d7-a6b4-407e-b3d0-ac3ee4440a94)

## Environment

Tested with:

- GraalVM CE 25.4.4.1.1
- Clojure 1.12.6
- native-image 25.0.4.1.1

## License

See [LICENSE](LICENSE) for details.
