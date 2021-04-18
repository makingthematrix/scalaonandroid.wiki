I found out about this issue when trying to add jsoniter - a Scala library - as a dependency in pom.xml. In compilation with `mvn compile` I got this warning:
```
[INFO] Toolchain in javafx-maven-plugin null
[WARNING] There are 1 pathException(s). The related dependencies will be ignored.
[WARNING] Dependency: /home/makingthematrix/.m2/repository/com/github/plokhotnyuk/jsoniter-scala/jsoniter-scala-core_2.13/2.7.1/jsoniter-scala-core_2.13-2.7.1.jar
   - exception: Unable to derive module descriptor for /home/makingthematrix/.m2/repository/com/github/plokhotnyuk/jsoniter-scala/jsoniter-scala-core_2.13/2.7.1/jsoniter-scala-core_2.13-2.7.1.jar
   - cause: jsoniter.scala.core.2.13: Invalid module name: '2' is not a Java identifier
```

and then in runtime the app crashed when it tried to access the jsoniter code in `eu.model.Country.toJsonString(Country.scala:40)`:
```
Exception in Application init method
java.lang.reflect.InvocationTargetException
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at javafx.graphics/com.sun.javafx.application.LauncherImpl.launchApplicationWithArgs(LauncherImpl.java:464)
	at javafx.graphics/com.sun.javafx.application.LauncherImpl.launchApplication(LauncherImpl.java:363)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:62)
	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/sun.launcher.LauncherHelper$FXHelper.main(LauncherHelper.java:1051)
Caused by: java.lang.RuntimeException: Exception in Application init method
	at javafx.graphics/com.sun.javafx.application.LauncherImpl.launchApplication1(LauncherImpl.java:895)
	at javafx.graphics/com.sun.javafx.application.LauncherImpl.lambda$launchApplication$2(LauncherImpl.java:195)
	at java.base/java.lang.Thread.run(Thread.java:834)
Caused by: java.lang.NoClassDefFoundError: com/github/plokhotnyuk/jsoniter_scala/core/JsonValueCodec
	at eu.model.Country.toJsonString(Country.scala:40)
	at eu.Main.$anonfun$init$2(Main.scala:50)
	at scala.collection.immutable.List.map(List.scala:246)
	at scala.collection.immutable.List.map(List.scala:79)
	at eu.Main.init(Main.scala:50)
	at javafx.graphics/com.sun.javafx.application.LauncherImpl.launchApplication1(LauncherImpl.java:824)
	... 2 more
Caused by: java.lang.ClassNotFoundException: com.github.plokhotnyuk.jsoniter_scala.core.JsonValueCodec
	at java.base/jdk.internal.loader.BuiltinClassLoader.loadClass(BuiltinClassLoader.java:581)
	at java.base/jdk.internal.loader.ClassLoaders$AppClassLoader.loadClass(ClassLoaders.java:178)
	at java.base/java.lang.ClassLoader.loadClass(ClassLoader.java:522)
	... 8 more
Exception running application eu.Main
```

In short, and this is my current, very simple and probably a bit wrong reasoning, the problem lies in that in Scala we use the Scala version number as a part of the module name (?), e.g.         
```
<dependency>
   <groupId>com.github.plokhotnyuk.jsoniter-scala</groupId>
   <artifactId>jsoniter-scala-core_2.13</artifactId>
   <version>2.7.1</version>
</dependency>
```
and since Java 9 it is misunderstood - the name shouldn't contain the underscore, and possibly there's also a problem with numbers and the dot character.

###Links:
* https://dzone.com/articles/automatic-module-name-calling-all-java-library-maintainers
* https://users.scala-lang.org/t/scala-jdk-11-and-jpms/6102
* https://stackoverflow.com/questions/48714633/automatic-module-name-containing-number/48714979#48714979
* https://stackoverflow.com/questions/46683561/how-to-resolve-a-maven-dependency-with-a-name-that-is-not-compliant-with-the-jav/46685325#46685325
* https://stackoverflow.com/questions/59844195/how-to-add-spark-dependencies-in-spring-boot-multi-module-java-11-project/59844858#59844858
* https://stackoverflow.com/questions/46501388/unable-to-derive-module-descriptor-for-auto-generated-module-names-in-java-9

###Possible solutions:
1. Migrate from maven to sbt. There are two maven plugins which will make it hard: `javafx-maven-plugin` and Gluon's `client-maven-plugin`. For JavaFX, we have an SBT alternative (https://github.com/QuadStingray/sbt-javafx/) and also ScalaFX has a solution that doesn't involve a plugin, as far as I know. The Gluon's plugin (https://github.com/gluonhq/client-maven-plugin) is a tougher cookie. More research needed.
2. Hack Maven, probably by writing a plugin. I need to re-pack every downloaded Scala jar and add a manifest file that will provide a module name valid for Java/Maven. Probably something like: `jar --update --file jsoniter-scala-core_2.13.jar --manifest=manifest.fix`.