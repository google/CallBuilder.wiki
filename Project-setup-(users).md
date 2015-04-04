#Eclipse
- Download a release jar (`CallBuilderProcessor.jar`) from https://github.com/google/CallBuilder/releases
- Right-click your project in the *Package Explorer*, then select *Build Path ▶︎ Configure Build Path*
- Click the *Libraries* tab
- Click the *Add External JARs...* button and select `CallBuilderProcessor.jar`
- With the project properties dialog still open, click on the *Java Compiler* / *Annotation Processing* entry in the left-hand view
- Make sure *Enable annotation processing* is checked in the right-hand side
- Click the *Factory Path* entry underneath *Annotation Processing* and add `CallBuilderProcessor.jar` using the *Add External JARs...* button.

#Bazel
Copy the files in the CallBuilder repository to your workspace. Then, in your
`java_library` or `java_binary` target, simply add a dependency on CallBuilder
in the `deps` attribute:

```python
java_library(
    name = "person",
    srcs = ["Person.java"],
    deps = [
        "//java/com/google/callbuilder",
        "//java/com/google/callbuilder/style",
    ],
)
```

If you already have JSR305, JUnit4, or Hamcrest libraries in your workspace, you may have to adjust the label references from CallBuilder rules to point to the correct locations of these libraries. Note that JUnit4 and Hamcrest are only necessary if you want to run the tests.

#IntelliJ
_TODO_

#javac
_TODO_