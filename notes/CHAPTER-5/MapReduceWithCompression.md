# Hadoop Output Formats and Compression Configuration

## 1. The MaxTemperatureWithCompression Example

The following example demonstrates how to enable output compression in a MapReduce job:

```java
public class MaxTemperatureWithCompression {
    public static void main(String[] args) throws Exception {
        if (args.length != 2) {
            System.err.println("Usage: MaxTemperatureWithCompression <input path> " +
                "<output path>");
            System.exit(-1);
        }

        Job job = new Job();
        job.setJarByClass(MaxTemperature.class);

        FileInputFormat.addInputPath(job, new Path(args[0]));
        FileOutputFormat.setOutputPath(job, new Path(args[1]));

        job.setOutputKeyClass(Text.class);
        job.setOutputValueClass(IntWritable.class);

        FileOutputFormat.setCompressOutput(job, true);
        FileOutputFormat.setOutputCompressorClass(job, GzipCodec.class);

        job.setMapperClass(MaxTemperatureMapper.class);
        job.setCombinerClass(MaxTemperatureReducer.class);
        job.setReducerClass(MaxTemperatureReducer.class);

        System.exit(job.waitForCompletion(true) ? 0 : 1);
    }
}
```

### Understanding the example

**1. Validate command-line arguments**

```java
if (args.length != 2) {
    System.err.println("Usage: MaxTemperatureWithCompression <input path> " +
        "<output path>");
    System.exit(-1);
}
```

The program expects two arguments:

- `args[0]`: Input directory containing temperature records.
- `args[1]`: Output directory where Hadoop writes the results.

**2. Create and configure the job**

```java
Job job = new Job();
job.setJarByClass(MaxTemperature.class);
```

- `new Job()` creates the MapReduce job configuration.
- `setJarByClass()` tells Hadoop to locate the JAR containing `MaxTemperature.class`. **Hadoop uses this JAR to make the application's classes available to the machines executing the job.**

**3. Configure input and output paths**

```java
FileInputFormat.addInputPath(job, new Path(args[0]));
FileOutputFormat.setOutputPath(job, new Path(args[1]));
```

These methods specify where **Hadoop** reads input data and where it writes the results.

Notice that `setOutputPath()` only configures the output directory. **It does not explicitly select an output format.**

**4. Configure output key and value types**

```java
job.setOutputKeyClass(Text.class);
job.setOutputValueClass(IntWritable.class);
```

These methods specify the Java types of the keys and values produced by the job:

- `Text`: Hadoop's string-like type.
- `IntWritable`: Hadoop's integer type.

**5. Enable output compression**

```java
FileOutputFormat.setCompressOutput(job, true);
FileOutputFormat.setOutputCompressorClass(job, GzipCodec.class);
```

These two methods configure output compression:

- `setCompressOutput(job, true)` enables compression.
- `setOutputCompressorClass(job, GzipCodec.class)` selects Gzip as the compression codec.

As a result, Hadoop writes compressed output files, typically with a `.gz` extension.

**6. Configure the MapReduce processing classes**

```java
job.setMapperClass(MaxTemperatureMapper.class);
job.setCombinerClass(MaxTemperatureReducer.class);
job.setReducerClass(MaxTemperatureReducer.class);
```

These methods tell Hadoop which classes to use for the Map, Combine, and Reduce stages.

**7. Submit the job and wait for completion**

```java
System.exit(job.waitForCompletion(true) ? 0 : 1);
```

This submits the job and waits for it to finish:

- Returns exit code `0` if the job succeeds.
- Returns exit code `1` if the job fails.

---

## 2. SequenceFileOutputFormat

The example uses:

```java
FileOutputFormat.setOutputPath(job, new Path(args[1]));
```

But it never specifies:

```java
job.setOutputFormatClass(SequenceFileOutputFormat.class);
```

Therefore, Hadoop uses its default output format, which is `TextOutputFormat`.

Consequently, the output is compressed using Gzip, but SequenceFile compression modes (`NONE`, `RECORD`, and `BLOCK`) are irrelevant to this example.

### Configuring SequenceFile Output

If we want to write compressed SequenceFiles instead, we must explicitly configure the output format:

```java
job.setOutputFormatClass(SequenceFileOutputFormat.class);

FileOutputFormat.setCompressOutput(job, true);
FileOutputFormat.setOutputCompressorClass(job, GzipCodec.class);

SequenceFileOutputFormat.setOutputCompressionType(
    job, SequenceFile.CompressionType.BLOCK
);
```

With this configuration, Hadoop knows to:

1. Write output in SequenceFile format.
2. Enable output compression.
3. Use Gzip as the compression codec.
4. Compress groups of records using SequenceFile's block compression mode.

---

## 3. Understanding the Three Configuration Methods

| Method | Responsibility | Applies to |
|---|---|---|
| `FileOutputFormat.setCompressOutput()` | Enables or disables output compression | File-based output formats |
| `FileOutputFormat.setOutputCompressorClass()` | Selects the compression codec | File-based output formats |
| `SequenceFileOutputFormat.setOutputCompressionType()` | Selects `NONE`, `RECORD`, or `BLOCK` compression | SequenceFile output only |

These methods control different aspects of output compression.

