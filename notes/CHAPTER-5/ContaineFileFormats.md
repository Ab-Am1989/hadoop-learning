# Hadoop Compression: Container File Formats, SequenceFile, and Parquet

## 1. Why Does Hadoop Need Compression?

Hadoop processes large datasets, so compression is useful for reducing:

- **Storage requirements:** Compressed data occupies less disk space.
- **Network traffic:** Less data needs to be transferred between nodes.
- **Disk I/O:** Reading and writing smaller amounts of data can improve performance.

However, choosing a compression format involves a trade-off between compression ratio and processing speed.

- A high compression ratio reduces storage and network usage but may require more CPU time.
- A fast compressor reduces the CPU time spent compressing and decompressing data but may produce larger files.

For Hadoop workloads, compression must also support **splitting**, which allows multiple mappers to process different portions of a dataset in parallel.

## 2. What Is a Container File Format?

A container file format is a defined structure for storing data together with information that describes how the data is organized and accessed.

For example, imagine a dataset containing employee records:

| Name | Age | Salary |
| ---- | --: | -----: |
| Ali  |  30 |   5000 |
| Sara |  27 |   4500 |
| Reza |  35 |   6000 |
| Mina |  29 |   5200 |

A simple text file could store these records as lines. A container format, however, defines how records are represented and organized inside the file. Depending on the format, it may also contain:

- A header describing the data structure.
- Records or groups of records.
- Metadata describing the stored data.
- Compression information.
- Boundaries that allow parts of the file to be accessed independently.

Examples of container formats used in Hadoop include:

| Format        | Data organization                              |
| ------------- | ---------------------------------------------- |
| SequenceFile  | Key-value records                              |
| Avro datafile | Serialized records, together with their schema |
| ORC           | Columnar data organized into stripes           |
| Parquet       | Columnar data organized into row groups        |

The important distinction is:

- **Container format:** Defines how data is organized and stored.
- **Compression algorithm:** Defines how the data is compressed and decompressed.

For example, a Parquet file can use Snappy compression. Parquet defines the file structure, while Snappy compresses the data.

## 3. Why Are Container Formats Useful for Hadoop?

To understand their importance, consider two ways of storing a large dataset.

### 3.1 Compressing the entire file as one stream

Suppose you have a 1 GB employee dataset compressed using gzip:

```text
employees.gz
+----------------------------------+
|       One compressed stream      |
+----------------------------------+
```

Ordinary gzip compression produces a continuous compressed stream. A decompressor generally needs the preceding decompression state to continue reading from a later position.

Consequently, Hadoop cannot normally start decompressing an arbitrary portion of this file independently.

Even if the file spans several HDFS blocks, this does not mean that Hadoop can assign each block to a separate mapper.

The result is limited parallelism: the compressed file is generally processed by one mapper.

### 3.2 Using a container format with independently accessible units

Now consider a container format that organizes data into independently compressed blocks:

```text
employees.seq
+----------------------------------+
| Header                           |
+----------------------------------+
| Block 1 (compressed)             |
+----------------------------------+
| Block 2 (compressed)             |
+----------------------------------+
| Block 3 (compressed)             |
+----------------------------------+
| Block 4 (compressed)             |
+----------------------------------+
```

Because the blocks can be decompressed independently, Hadoop can assign different blocks to different mappers:

```text
Mapper 1  <--- Block 1
Mapper 2  <--- Block 2
Mapper 3  <--- Block 3
Mapper 4  <--- Block 4
```

Each mapper can access and decompress its assigned data without first decompressing all preceding blocks.

This is what the book means when it says container formats support both **compression and splitting**.

Splitting does not mean starting decompression at any arbitrary byte position. The format provides valid boundaries and the necessary information to access data independently.

## 4. SequenceFile

SequenceFile is a Hadoop-native binary file format that stores data as a sequence of key-value pairs.

For example:

| Key          | Value          |
| ------------ | -------------- |
| employee-001 | Ali, 30, 5000  |
| employee-002 | Sara, 27, 4500 |
| employee-003 | Reza, 35, 6000 |

The key identifies a record, while the value contains its associated data.

A SequenceFile has a header containing information such as the key and value classes and compression settings, followed by its records.

### 4.1 SequenceFile compression modes

SequenceFile supports three compression modes:

**1. No compression**

Neither keys nor values are compressed.

**2. Record compression**

Each record's value is compressed independently. Keys are not compressed.

```text
SequenceFile
    |
    +-- Record 1
    |      +-- Key 1
    |      +-- Compressed Value 1
    |
    +-- Record 2
    |      +-- Key 2
    |      +-- Compressed Value 2
    |
    +-- Record 3
           +-- Key 3
           +-- Compressed Value 3
```

**3. Block compression**

Multiple records are collected into a block, and their keys and values are compressed together.

```text
SequenceFile
    |
    +-- Block 1
    |      +-- Records 1–100
    |      +-- Compressed together
    |
    +-- Block 2
    |      +-- Records 101–200
    |      +-- Compressed together
    |
    +-- Block 3
           +-- Records 201–300
           +-- Compressed together
```

Block compression is particularly relevant to Hadoop because blocks can be decompressed independently, allowing the file to be split for parallel processing.

### 4.2 When is SequenceFile useful?

SequenceFile is particularly suitable for Hadoop applications that work with key-value pairs.

For example, one MapReduce job can produce a SequenceFile containing intermediate results, and another job can consume it:

```text
Input Data
    |
    v
MapReduce Job 1
    |
    v
Compressed SequenceFile
    |
    v
MapReduce Job 2
```

It provides a convenient way to store and exchange Hadoop records.

## 5. Parquet

Parquet is a columnar file format designed for efficient storage and analytical processing of structured data.

Unlike SequenceFile, which stores key-value records, Parquet organizes data by columns.

Consider this employee table:

| Name | Age | Salary |
| ---- | --: | -----: |
| Ali  |  30 |   5000 |
| Sara |  27 |   4500 |
| Reza |  35 |   6000 |
| Mina |  29 |   5200 |

There are two basic ways to organize this data.

### 5.1 Row-oriented organization

A row-oriented format stores all fields belonging to a record together:

```text
Row 1: Ali, 30, 5000
Row 2: Sara, 27, 4500
Row 3: Reza, 35, 6000
Row 4: Mina, 29, 5200
```

### 5.2 Column-oriented organization

A columnar format stores values belonging to the same column together:

```text
Name:   Ali, Sara, Reza, Mina
Age:    30, 27, 35, 29
Salary: 5000, 4500, 6000, 5200
```

This is the fundamental idea behind Parquet.

### 5.3 Why is columnar storage useful?

Imagine a dataset containing 100 columns and millions of records.

You want to calculate the average salary.

A row-oriented format may require reading records containing all 100 columns, even though you only need the Salary column.

With Parquet, an analytical engine can read only the Salary column and skip the others.

This is called **column pruning**.

Benefits include:

- Less data read from disk.
- Reduced disk I/O.
- Less unnecessary data transferred.
- Potentially better compression because values in the same column often have similar types and patterns.

## 6. Understanding Parquet's Internal Structure

Parquet organizes data using a hierarchy of four main levels:

1. File
2. Row group
3. Column chunk
4. Page

Let's understand these levels using the employee table.

### 6.1 Start with the complete table

Suppose we have six employees:

| Row | Name | Age | Salary |
| --: | ---- | --: | -----: |
|   1 | Ali  |  30 |   5000 |
|   2 | Sara |  27 |   4500 |
|   3 | Reza |  35 |   6000 |
|   4 | Mina |  29 |   5200 |
|   5 | John |  32 |   5500 |
|   6 | Mary |  26 |   4800 |

### 6.2 Row group: Divide the table horizontally

A row group is a collection of rows from the original table.

For this example, suppose Parquet divides the six rows into two groups:

**Row Group 1: Rows 1–3**

| Name | Age | Salary |
| ---- | --: | -----: |
| Ali  |  30 |   5000 |
| Sara |  27 |   4500 |
| Reza |  35 |   6000 |

**Row Group 2: Rows 4–6**

| Name | Age | Salary |
| ---- | --: | -----: |
| Mina |  29 |   5200 |
| John |  32 |   5500 |
| Mary |  26 |   4800 |

Conceptually:

```text
Parquet File
    |
    +---- Row Group 1 (Rows 1–3)
    |
    +---- Row Group 2 (Rows 4–6)
```

### 6.3 Column chunk: Divide each row group by columns

Within each row group, Parquet stores each column separately.

For example, Row Group 1 contains three column chunks:

```text
Row Group 1
    |
    +---- Name Column Chunk
    |       Ali
    |       Sara
    |       Reza
    |
    +---- Age Column Chunk
    |       30
    |       27
    |       35
    |
    +---- Salary Column Chunk
            5000
            4500
            6000
```

Row Group 2 has its own three column chunks:

```text
Row Group 2
    |
    +---- Name Column Chunk
    |       Mina
    |       John
    |       Mary
    |
    +---- Age Column Chunk
    |       29
    |       32
    |       26
    |
    +---- Salary Column Chunk
            5200
            5500
            4800
```

A **column chunk** is therefore the data for one particular column within one particular row group.

This is the key to understanding Parquet's columnar organization.

### 6.4 Page: Divide a column chunk into smaller units

A column chunk can be divided into smaller units called pages.

For example:

```text
Row Group 1
    |
    +---- Name Column Chunk
    |       +---- Page 1
    |       +---- Page 2
    |
    +---- Age Column Chunk
    |       +---- Page 1
    |       +---- Page 2
    |
    +---- Salary Column Chunk
            +---- Page 1
            +---- Page 2
```

Pages are the smaller units within column chunks. They are used for encoding and compression.

For example, Parquet may encode values efficiently and then compress the encoded data using Snappy.

The number and size of pages are not fixed; they depend on the writer's configuration and the amount of data.

### 6.5 Complete Parquet hierarchy

Putting everything together:

```text
Parquet File
│
├── Row Group 1 (Rows 1–3)
│   │
│   ├── Name Column Chunk
│   │   ├── Page 1
│   │   └── Page 2
│   │
│   ├── Age Column Chunk
│   │   ├── Page 1
│   │   └── Page 2
│   │
│   └── Salary Column Chunk
│       ├── Page 1
│       └── Page 2
│
└── Row Group 2 (Rows 4–6)
    │
    ├── Name Column Chunk
    │   ├── Page 1
    │   └── Page 2
    │
    ├── Age Column Chunk
    │   ├── Page 1
    │   └── Page 2
    │
    └── Salary Column Chunk
        ├── Page 1
        └── Page 2
```

The hierarchy can be remembered as:

| Level        | Meaning                                 |
| ------------ | --------------------------------------- |
| File         | The entire Parquet file                 |
| Row group    | A group of rows from the original table |
| Column chunk | One column's data within a row group    |
| Page         | A smaller unit within a column chunk    |

### 6.6 How does this structure help processing?

Suppose you want to calculate the average salary.

You don't need the Name or Age columns.

An analytical engine can read the Salary column chunks from the row groups and skip the other column chunks:

```text
Parquet File
    |
    +---- Row Group 1
    |       +---- Salary Column Chunk  <-- Read
    |       +---- Name Column Chunk    <-- Skip
    |       +---- Age Column Chunk     <-- Skip
    |
    +---- Row Group 2
            +---- Salary Column Chunk  <-- Read
            +---- Name Column Chunk    <-- Skip
            +---- Age Column Chunk     <-- Skip
```

This reduces the amount of data that must be read.

Row groups also provide useful units for parallel processing. Different row groups can be assigned to different workers, while column chunks allow those workers to read only the columns required by a query.

## 7. SequenceFile vs. Parquet

| Feature      | SequenceFile                                      | Parquet                              |
| ------------ | ------------------------------------------------- | ------------------------------------ |
| Organization | Key-value records                                 | Columnar                             |
| Main purpose | Hadoop record storage and processing              | Analytical data storage and querying |
| Compression  | None, record, or block compression                | Compression of column data           |
| Splitting    | Supports block-based splitting                    | Supports row-group-based processing  |
| Data access  | Records and key-value pairs                       | Efficient access to selected columns |
| Typical use  | Hadoop processing pipelines and intermediate data | Large analytical datasets            |

### When to use SequenceFile

Consider a MapReduce pipeline where one job produces key-value pairs and another job consumes them.

SequenceFile is a natural choice because it is designed around Hadoop's key-value processing model.

### When to use Parquet

Consider a large dataset containing hundreds of columns, where analytical queries usually access only a few columns.

Parquet is a good choice because it allows query engines to read only the required columns.

## 8. Choosing a Compression Strategy in Hadoop

The book presents three approaches, roughly ordered from most to least effective.

### Approach 1: Use a container format that supports compression and splitting

Examples:

- SequenceFile
- Avro datafile
- ORC
- Parquet

These formats organize data into units that can be accessed independently and support compression.

A fast compressor such as LZO, LZ4, or Snappy is generally a good choice.

For example:

```text
Parquet File
    |
    +---- Row Group 1
    |       +---- Column chunks (compressed with Snappy)
    |
    +---- Row Group 2
    |       +---- Column chunks (compressed with Snappy)
    |
    +---- Row Group 3
            +---- Column chunks (compressed with Snappy)
```

The container format provides the structure, while the compression algorithm compresses the data.

### Approach 2: Use a splittable compression format

If you are working with a format that does not provide its own independently compressed data units, you can choose a compression format that supports splitting.

Examples:

- **BZip2:** Supports splitting but is relatively slow.
- **LZO:** Can support splitting when accompanied by an appropriate index.

An index helps Hadoop locate valid decompression starting points.

### Approach 3: Split the data in the application and compress each chunk separately

Another option is to divide the original dataset into separate files or chunks before compression.

For example:

```text
Original Dataset
    |
    +---- Chunk 1 --> Compress --> chunk-1.gz
    |
    +---- Chunk 2 --> Compress --> chunk-2.gz
    |
    +---- Chunk 3 --> Compress --> chunk-3.gz
    |
    +---- Chunk 4 --> Compress --> chunk-4.gz
```

Even if gzip is not splittable, each compressed file can be processed independently because it is a separate compression stream.

The book recommends choosing the chunk size so that each compressed chunk is approximately the size of an HDFS block.

This helps align the application-created chunks with HDFS storage and processing units.

## 9. Important Distinctions to Remember

| Concept                | Meaning                                                                      |
| ---------------------- | ---------------------------------------------------------------------------- |
| Container format       | Defines how data is organized inside a file                                  |
| Compression algorithm  | Defines how data is compressed and decompressed                              |
| Splittable compression | Allows independent decompression from valid positions in a compressed stream |
| Row group              | A group of rows in a Parquet file                                            |
| Column chunk           | One column's data within a Parquet row group                                 |
| Page                   | A smaller unit within a Parquet column chunk                                 |
| HDFS block             | A physical storage unit used by HDFS to store file data                      |
| Input split            | A logical unit of input assigned to a mapper                                 |

**Important:** An HDFS block, a MapReduce input split, and a container-format unit such as a Parquet row group are different concepts. They may be related when Hadoop plans processing, but they are not interchangeable.

## 10. Final Takeaway

The central idea of the book's recommendation is to avoid compressing a large dataset as one continuous stream when you need parallel processing.

Prefer a structured container format that organizes data into independently accessible units and supports compression.

Then choose a suitable compression algorithm:

- The **container format** determines how data is organized and accessed.
- The **compression algorithm** determines how data is compressed.
- The **splitting capability** allows Hadoop to process different portions in parallel.

For example, Parquet combined with Snappy provides columnar organization, efficient compression, and the ability to process different row groups in parallel.

This combination makes container formats particularly useful for large-scale Hadoop workloads.
