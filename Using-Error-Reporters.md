**This page needs to be updated to fit current development!**

Occasionally, the network or the library may fail with errors, which can cause issues for programs if they are not dealt with.  To catch these errors, you can add error reporters to servers and clients, which will report the error to a specified output destination.

To add an error reporter, call the `addErrorReporter()` method on the server or client:

```java
server.addErrorReporter(reporter);
```

##Types of Error Reporters##

**Default Reporters:**

These reporters write their errors to the `System.out` print stream.  An instance can be obtained by calling the appropriate method in `ErrorReporterFactory`:

```java
ErrorReporter reporter = ErrorReporterFactory.newInstance();
```

**Output Stream Reporters:**

These reporters write their errors to a specified output stream.  An instance can be obtained by either calling the constructor or calling the appropriate method in `ErrorReporterFactory`:

```java
ErrorReporter reporter = new StreamErrorReporter(outputStream);

// OR

reporter = ErrorReporterFactory.newInstance(outputStream);
```

**Print Stream Reporters:**

These reporters write their errors to a specified print stream.  An instance can be obtained by either calling the constructor or calling the appropriate method in `ErrorReporterFactory`:

```java
ErrorReporter reporter = new PrintStreamErrorReporter(printStream);

// OR

reporter = ErrorReporterFactory.newInstance(printStream);
```

**File Reporters:**

These reporters write their errors to a specified file.  An instance can be obtained by either calling the constructor or calling the appropriate method in `ErrorReporterFactory`:

```java
ErrorReporter reporter = new FileErrorReporter(file);

// OR

reporter = ErrorReporterFactory.newInstance(file);
```