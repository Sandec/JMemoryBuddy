### 0.6.1 (unreleased)
* When something isn't collected in time, JMemoryBuddy now waits up to twice as long. If it is collected by then, the test fails with "collected too late" instead of reporting a leak.
* The "unstable" warning is now printed when more than 50% of the time was used, and shows the correct percentage. Before, it was always 0% or 100%.
* An object that is collected in the last step no longer fails the test.

### 0.6.0 (June 14, 2026)
* On a failed leak check, JMemoryBuddy now reads back the heap dump it creates and prints the strong-reference path from a GC root to each not-collected object — no need to open VisualVM/MAT for the common case. Dependency-free; disable with `-Djmemorybuddy.printPath=false`.

### 0.5.6 (October 29, 2024)
* Changed module name to `one.jpro.jmemorybuddy`.
* Changed root package to `one.jpro.jmemorybuddy`.
* Updated Gradle build configuration to publish to Maven Central Sonatype.

### 0.5.5 (July 11, 2024)
* Modularize `JMemoryBuddy` artifact to be in compliance with the Java Platform Module System.
* Set minimum Java version to 11
* Enable JUnit 5 tests running in the CI builds

### 0.5.4
* Slightly improved error messages
* Updated CI to use also use Java17 and Java21
* Updated to JUnit 5
* Removed accidentally committed jol dependency.

### 0.5.3
* Updated build

### 0.5.2
 * Fixed ConcurrentModificationException in JMemoryBuddyLife.
 * Upated the Gradle Build and how the publishing works.

### 0.5.1
 * Replace the PhantomReference in JMemoryBuddyLife with a WeakReference, 
   because it wasn't necessary.

### 0.5.0
 * Added JMemoryBuddyLife, to monitor a running JVM for memory leaks.

### 0.2.6
 * Minor updates and refactoring.

### 0.2.5
 * The heap dumps are now saved by default in the directory `target` or `build` if they exist.

### 0.2.4
 * Updated JavaDoc.

### 0.2.3
 * Added JavaDoc.
 * Made various fields and methods private.

### 0.2.2
 * If something get's collected but is marked with `assertNotCollectable`, then the original result of the toString method is used for the error output.
 * Minor improvements/bugfixes to the error messages.

### 0.2.1
 * The following values are now also configurable: `-Djmemorybuddy.createHeapDump` and `-Djmemorybuddy.garbageAmount` 
### 0.2.0
 * Added "Automatic-Module-Name" for better compatibility with jigsaw / Java11.
 * Various variables are now configurable with systemproperties.
 * The method testMemory now shares it's counter when checking whether a element has been collected. 
 This makes the time required to check constant independent of the number of references to checked.

### 0.1.2
 * Changed the error from RuntimeException to AssertionError. This is the same behaviour as junit.