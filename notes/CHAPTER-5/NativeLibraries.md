# Hadoop Native Libraries

## 1. What Are Native Implementations?

Hadoop is primarily written in Java, but it can use implementations written in native languages such as C and C++.

Unlike Java implementations, which execute through the JVM, native implementations are compiled into machine code for a specific operating system and processor architecture.

Native implementations can improve performance, particularly for computationally intensive operations such as compression and decompression.

## 2. Java Native Interface (JNI)

JNI (Java Native Interface) allows Java applications to interact with native code.

It provides the mechanism through which Java can:
- Load native shared libraries.
- Invoke functions implemented in C/C++.
- Exchange data between Java and native code.

## 3. Hadoop Native Libraries

Hadoop provides native functionality through `libhadoop.so`, a Linux shared library.

It provides native integrations that allow Hadoop's Java APIs to use external native libraries.

Hadoop does not necessarily develop the compression algorithms itself; it integrates with existing libraries.

Examples:

| Compression | Native Library |
|---|---|
| gzip / DEFLATE | zlib |
| bzip2 | libbz2 |
| LZO | LZO |
| LZ4 | LZ4 |
| Snappy | Snappy |

## 4. Loading Native Libraries

The JVM uses the `java.library.path` system property to locate native shared libraries.

Hadoop's startup scripts configure this path automatically.

By default, Hadoop detects and loads compatible native libraries when available.

To check their availability:

```bash
hadoop checknative -a
```

Native libraries can also be disabled using:

```xml
<property>
    <name>io.native.lib.available</name>
    <value>false</value>
</property>
```

When disabled, Hadoop uses Java implementations where available.

## 5. Java vs. Native Implementations

| Java | Native |
|---|---|
| Written in Java | Written in C/C++ or similar languages |
| Executed by JVM | Executed as native machine code |
| Generally platform-independent | Platform-dependent |
| No JNI required | Requires JNI integration |
| JVM-managed memory | Native memory management |

**Note:** Native implementations can offer better performance, but introduce platform dependencies, JNI overhead, and additional deployment complexity.

## 6. Execution Architecture

```text
                                Hadoop Application
                                        |
                                    Java APIs
                                        |
                                       JNI
                                        |
                                  libhadoop.so
                                        |
                                External Native Libraries
                                        |
                                Compression / Decompression
```

**Key takeaway:** Hadoop uses JNI and `libhadoop.so` to bridge its Java ecosystem with optimized native libraries, allowing it to benefit from their performance without reimplementing compression algorithms.
