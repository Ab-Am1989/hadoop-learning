# The Writable Interface
## DataOutput and DataInput

```java
import java.io.DataOutput;
import java.io.DataInput;
```

They are **Java interfaces** from the `java.io` package. They define how Java writes and reads primitive data types in binary form.

For example, `DataOutput` and `DataInput` defines corresponding writing and reading methods:

```java
# DataOutput
writeInt(int value);
writeLong(long value);
writeBoolean(boolean value);
writeUTF(String value);

# DataInput
readInt();
readLong();
readBoolean();
readUTF();
```

`out` is an object of a class that implements the `DataOutput` interface. It writes the integer 163 into a binary stream.

```java
out.writeInt(163);
```

By using these interfaces, Hadoop doesn't require each Writable implementation to know where its bytes come from or where they will be written. This makes Writable implementations independent of the actual source and destination of the data.

```java
public interface Writable {
    void write(DataOutput out) throws IOException;
    void readFields(DataInput in) throws IOException;
}
```
Notice that `Writable` doesn't specify a file, network connection, or memory buffer. It only requires an object that implements `DataOutput` or `DataInput`.

For example, consider:
```java
public void write(DataOutput out) throws IOException {
    out.writeInt(value);
}
```
This method doesn't care where the bytes go. It only knows that `out` provides a `writeInt()` operation.

**The actual destination** depends on the **implementation of** `DataOutput` that you pass to it. That means, different destinations, same serialization logic.

| Destination | Output implementation |
|---|---|
| In-memory byte array | `DataOutputStream` wrapping `ByteArrayOutputStream` |
| File | `DataOutputStream` wrapping `FileOutputStream` |
| Network | `DataOutputStream` wrapping a network socket's output stream |

The same principle applies to reading.

             Writable object
                    |
                    |
             write(DataOutput)
                    |
                    ▼
              DataOutput
               (interface)
                    |
          ┌─────────┼─────────┐
          ▼         ▼         ▼
       Memory      File     Network

## IntWritable

IntWritable is a **class** provided by Hadoop and could be imported it using:

```java
import org.apache.hadoop.io.IntWritable;
```

It is a Hadoop wrapper around Java's primitive `int` type. The difference is that `IntWritable` implements Hadoop's Writable interface, so it knows how to serialize and deserialize its value.

Compare:

```java
int number = 163;
IntWritable writable = new IntWritable(163);
```

Sample Implementation:

```java
public class IntWritable implements Writable {

    private int value;

    public void write(DataOutput out) throws IOException {
        out.writeInt(value);
    }

    public void readFields(DataInput in) throws IOException {
        value = in.readInt();
    }
}
```

## ByteArrayOutputStream, DataOutputStream, and DataOutput

### ByteArrayOutputStream

```java
ByteArrayOutputStream out = new ByteArrayOutputStream();
```

This is a **Java class** that provides an in-memory destination for bytes. When you write bytes into it, they are collected in an internal byte array. Think of it as an expandable container that collects bytes in memory.

For example, the following statement writes a single byte `0x41` to its internal buffer.

```java
out.write(65);
```
retrieve all collected bytes:
‍‍
```java
byte[] bytes = out.toByteArray();
```

### DataOutput

`DataOutput` is an **interface**, not a class. We disscussed this in the [DataOutput and DataInput](#dataoutput-and-datainput) section.

### DataOutputStream

> A ByteArrayOutputStream is wrapped in a DataOutputStream (an implementation of DataOutput).

```
DataOutputStream dataOut = new DataOutputStream(out);
```

`DataOutputStream` is a **Java class** that **implements** the `DataOutput` **interface**.

It **wraps** another **output stream** and *provides methods for writing primitive types into it*.

Here, it wraps the `ByteArrayOutputStream`.

So the relationship is:

```
             DataOutput (interface)
                    ▲
                    │ implements
                    │
             DataOutputStream
                    │
                    │ wraps
                    ▼
             ByteArrayOutputStream
                    │
                    ▼
             Internal byte array
```

Let's follow what happens when we execute:
```java
dataOut.writeInt(163);
```

1. DataOutputStream receives the integer 163.
2. It converts the integer into four bytes.
3. It writes those bytes into the wrapped ByteArrayOutputStream.
4. ByteArrayOutputStream collects those bytes in its internal buffer.

The important distinction:

| Component | Type | Responsibility |
|---|---|---|
| `DataOutput` | Interface | Defines methods for writing primitive types |
| `DataOutputStream` | Class | Implements `DataOutput` and converts primitive values into bytes |
| `ByteArrayOutputStream` | Class | Collects the bytes in an in-memory buffer |

### All Together

```java
public static byte[] serialize(Writable writable) throws IOException {
    // Creates an empty in-memory buffer to collect bytes.
    ByteArrayOutputStream out = new ByteArrayOutputStream();
    /* Provides methods such as writeInt() and writeLong() to write primitive values
      into that
      buffer.
      DataOutputStream implements DataOutput which contains writeInt(),writeLong(),... methods */
    DataOutputStream dataOut = new DataOutputStream(out);

    /* Remember that writable implements Hadoop's Writable interface.
       Its write() method receives a DataOutput interface,
       and dataOut is an object that implements that interface.*/
    writable.write(dataOut);

    // Closes the output stream and releases its resources.
    dataOut.close();

    // Returns the collected bytes as a byte[].
    return out.toByteArray();
}
```

```java
IntWritable writable = new IntWritable(163);

byte[] bytes = serialize(writable);
```
The process looks like this:

```text
            IntWritable
                |
                | Contains the state: 163
                |
                ▼
            writable.write(dataOut)
                |
                | Uses DataOutput.writeInt(163)
                |
                ▼
            DataOutputStream
                |
                | Converts the integer into 4 big-endian bytes
                |
                ▼
            ByteArrayOutputStream
                |
                | Collects the bytes
                |
                ▼
            byte[]
                |
                ▼
            00 00 00 A3
```
