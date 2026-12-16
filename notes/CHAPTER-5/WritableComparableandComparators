# Hadoop WritableComparable and Comparators

## 1. Introduction

Comparison is an essential operation in Hadoop MapReduce because intermediate keys must be sorted during the shuffle and sort process.

Hadoop needs keys to support two capabilities:

1. **Serialization:** Keys (and values) must be written to disk and transferred between nodes.
2. **Comparison:** Keys must be compared with one another to establish their sort order.

Hadoop provides several interfaces and classes to support these requirements:

- `Writable`
- `Comparable`
- `WritableComparable`
- `Comparator`
- `RawComparator`
- `WritableComparator`

Understanding the relationships between these components helps explain how Hadoop compares keys efficiently.

## 2. Java Comparison Interfaces

Java provides two primary approaches to comparing objects: `Comparable` and `Comparator`.

### 2.1. Comparable

`java.lang.Comparable<T>` is an interface that defines the natural ordering of objects.

A class implements `Comparable` when its objects should know how to compare themselves with other objects of the same type.

It defines one method:

```java
int compareTo(T other);
```

For example:

```java
public class Person implements Comparable<Person> {
    int age;

    @Override
    public int compareTo(Person other) {
        return Integer.compare(this.age, other.age);
    }
}
```

Now, a `Person` object can compare itself with another `Person`:

```java
Person p1 = new Person();
p1.age = 30;

Person p2 = new Person();
p2.age = 20;

p1.compareTo(p2); // Returns a positive number
```

The return value indicates the ordering:

| Return value | Meaning |
|---|---|
| Negative | The current object is smaller |
| Zero | Both objects are equal for comparison |
| Positive | The current object is greater |

In this example, people are naturally ordered by age.

### 2.2. Comparator

`java.util.Comparator<T>` provides another way to compare objects.

Unlike `Comparable`, which defines comparison behavior inside the class being compared, `Comparator` defines comparison externally through a separate object.

It defines the following method:

```java
int compare(T o1, T o2);
```

For example, suppose we want to compare `Person` objects by age:

```java
Comparator<Person> ageComparator = new Comparator<Person>() {
    @Override
    public int compare(Person p1, Person p2) {
        return p1.age.compareTo(p2.age);
    }
};
```
or summarized:

```java
Comparator<Person> ageComparator =
    (p1, p2) -> Integer.compare(p1.age, p2.age);
```

We can also define another comparator to compare people by name:

```java
Comparator<Person> nameComparator =
    (p1, p2) -> p1.name.compareTo(p2.name);
```

Both comparators can be used with the same `Person` objects:

```java
ageComparator.compare(p1, p2);
nameComparator.compare(p1, p2);
```

This allows different comparison strategies without changing the `Person` class.

### 2.3. Comparable vs. Comparator

| Feature | Comparable | Comparator |
|---|---|---|
| Package | `java.lang` | `java.util` |
| Method | `compareTo(o)` | `compare(o1, o2)` |
| Comparison location | Inside the compared class | In a separate object |
| Purpose | Defines natural ordering | Defines external/custom ordering |
| Multiple strategies | Normally one natural ordering | Supports multiple comparison strategies |

**In short:**
- `Comparable`: An object knows how to compare itself with another object.
- `Comparator`: A separate object knows how to compare two other objects.

## 3. WritableComparable

Java's `Comparable` provides comparison capabilities, but Hadoop also needs serialization capabilities.

Hadoop defines the `WritableComparable` interface to combine both requirements:

```java
package org.apache.hadoop.io;

public interface WritableComparable<T>
    extends Writable, Comparable<T> {
}
```

It extends two interfaces:

| Interface | Responsibility |
|---|---|
| `Writable` | Defines serialization and deserialization |
| `Comparable<T>` | Defines object comparison through `compareTo()` |

Therefore, a class implementing `WritableComparable` can serialize its objects and compare them with other objects of the same type.

For example, Hadoop's `IntWritable` implements `WritableComparable<IntWritable>`:

```java
IntWritable w1 = new IntWritable(163);
IntWritable w2 = new IntWritable(67);

w1.compareTo(w2); // Returns a positive number
```

Here:
- `IntWritable` can serialize and deserialize integer values.
- It can compare two `IntWritable` objects using `compareTo()`.

This combination is important for MapReduce because intermediate keys must be serializable and comparable.

## 4. RawComparator

During MapReduce sorting, Hadoop performs a large number of key comparisons.

A straightforward approach would be to deserialize each key into a Java object before comparing it. However, repeatedly creating objects and deserializing data introduces unnecessary overhead.

To optimize this process, Hadoop provides `RawComparator`.

```java
package org.apache.hadoop.io;

import java.util.Comparator;

public interface RawComparator<T> extends Comparator<T> {

    int compare(
        byte[] b1, int s1, int l1,
        byte[] b2, int s2, int l2
    );
}
```

`RawComparator` extends Java's `Comparator<T>` and adds another comparison method.

Consequently, it supports two comparison approaches:

### 4.1. Object-based comparison

Inherited from `Comparator<T>`:

```java
int compare(T o1, T o2);
```

This method compares two Java objects.

### 4.2. Raw comparison

Introduced by `RawComparator`:

```java
int compare(
    byte[] b1, int s1, int l1,
    byte[] b2, int s2, int l2
);
```

This method compares two serialized records directly from byte arrays.

Its parameters are:

| Parameter | Meaning |
|---|---|
| `b1` | Byte array containing the first serialized record |
| `s1` | Starting position of the first record |
| `l1` | Length of the first record |
| `b2` | Byte array containing the second serialized record |
| `s2` | Starting position of the second record |
| `l2` | Length of the second record |

For example, consider two serialized `IntWritable` values:

```text
IntWritable(163) -> [00 00 00 A3]
IntWritable(67)  -> [00 00 00 43]
```

An optimized raw comparator can read the integer values directly from these byte arrays and compare them.

It does not need to:
1. Create an `IntWritable` object for the first value.
2. Deserialize the first value.
3. Create another object for the second value.
4. Deserialize the second value.
5. Compare the objects.

Instead, it compares the serialized representations directly.

This reduces object creation and deserialization overhead.

**Important:** `RawComparator` allows direct comparison of serialized data, but it does not require every implementation to use this optimization. An implementation can also deserialize the data before comparing it.

## 5. WritableComparator

`WritableComparator` is Hadoop's general-purpose implementation of `RawComparator` for `WritableComparable` classes.

It provides two main capabilities.

### 5.1. Default raw comparison implementation

Not every `WritableComparable` class provides an optimized implementation for comparing serialized bytes.

`WritableComparator` provides a default implementation of the raw `compare()` method.

Conceptually, it performs the following operations:

1. Receives the serialized representations of two objects.
2. Deserializes them into Java objects.
3. Invokes their `compareTo()` methods.
4. Returns the comparison result.

The process looks like this:

```text
Serialized bytes of object 1
          |
          v
      Deserialize
          |
          v
        Object 1
          |
          | compareTo()
          |
          v
     Comparison result
          ^
          |
          | compareTo()
          |
        Object 2
          ^
          |
      Deserialize
          ^
          |
Serialized bytes of object 2
```

This provides a general-purpose fallback implementation.

It allows Hadoop to compare serialized keys even when their classes do not implement an optimized raw comparison method.

Some Hadoop classes, such as `IntWritable`, provide specialized raw comparators that compare serialized data directly without creating Java objects.

### 5.2. Factory for RawComparator instances

`WritableComparator` also acts as a factory for obtaining comparator instances associated with `WritableComparable` classes.

For example:

```java
RawComparator<IntWritable> comparator =
    WritableComparator.get(IntWritable.class);
```

Let's break down this statement:

| Expression | Meaning |
|---|---|
| `IntWritable.class` | A reference to the `IntWritable` class itself, not an object instance |
| `WritableComparator.get()` | Requests a comparator suitable for that class |
| `RawComparator<IntWritable>` | The type of comparator returned |
| `comparator` | Variable that stores the returned comparator |

The `get()` method looks for a comparator registered for the specified class. If an appropriate comparator is registered, it returns it; otherwise, Hadoop can use a general-purpose comparator.

For `IntWritable`, Hadoop provides an optimized comparator.

The returned comparator can be used in two ways.

**Compare Java objects:**

```java
IntWritable w1 = new IntWritable(163);
IntWritable w2 = new IntWritable(67);

comparator.compare(w1, w2);
```

This invokes the object-based comparison method.

**Compare serialized representations:**

```java
byte[] b1 = serialize(w1);
byte[] b2 = serialize(w2);

comparator.compare(
    b1, 0, b1.length,
    b2, 0, b2.length
);
```

This invokes the raw comparison method, allowing the comparator to compare the serialized data directly.

Both comparisons return a positive number because `163 > 67`.

The important distinction is that `WritableComparator.get()` obtains the comparator, while `comparator.compare()` actually performs the comparison.

## 6. Relationship Between the Components

The following diagram summarizes the relationships:

```text
                   WritableComparable
                           |
                  extends two interfaces
                           |
                +----------+----------+
                |                     |
             Writable             Comparable
                |                     |
          Serialization           compareTo()
          and deserialization     Object comparison


                    RawComparator
                           |
                      extends
                           |
                      Comparator
                           |
                +----------+----------+
                |                     |
          Object comparison     Raw comparison
          compare(o1, o2)       compare(byte[], ...)


                  WritableComparator
                           |
                  Implements RawComparator
                           |
                +----------+----------+
                |                     |
         Default raw              Factory for
         comparison               comparators
         (deserialize and         (get the appropriate
          compare objects)         comparator)
```

The roles can be summarized as follows:

| Component | Responsibility |
|---|---|
| `Writable` | Defines serialization and deserialization |
| `Comparable` | Allows an object to compare itself with another object |
| `WritableComparable` | Combines serialization and object comparison |
| `Comparator` | Compares two objects externally |
| `RawComparator` | Supports object comparison and comparison of serialized bytes |
| `WritableComparator` | Provides a general-purpose `RawComparator` implementation and a factory for obtaining comparators |

## 7. Relationship with MapReduce Sorting

Comparison is particularly important during the MapReduce shuffle and sort process.

A simplified execution flow is:

```text
Map phase
    |
    | Mapper emits intermediate (key, value) pairs
    v
Map-side sorting
    |
    | Keys are compared and sorted
    v
Shuffle
    |
    | Intermediate records are transferred to reducers
    v
Reduce-side merging and sorting
    |
    | Records from different mappers are merged in key order
    v
Reduce phase
    |
    | Values belonging to the same key are grouped together
```

Hadoop uses key comparison to sort intermediate records and group values belonging to the same key.

The comparison logic determines the ordering of keys.

For example, a reducer may receive:

```text
apple  -> [2, 5, 1]
banana -> [3, 4]
```

This grouping allows the reducer to process all values associated with a particular key together.

The comparator is therefore an essential part of Hadoop's intermediate key sorting mechanism.

In normal MapReduce applications, developers generally define a suitable key type implementing `WritableComparable`. Hadoop obtains and uses the appropriate comparator internally. Developers can also provide custom comparators when they need a different key ordering.

## 8. Key Takeaways

1. **`Comparable`** defines how an object compares itself with another object through `compareTo()`.

2. **`Comparator`** defines an external comparison strategy through `compare()`.

3. **`WritableComparable`** combines Hadoop serialization with Java object comparison. It is commonly used for MapReduce key types.

4. **`RawComparator`** extends `Comparator` and adds the ability to compare serialized records directly, avoiding object creation and deserialization when an optimized implementation is available.

5. **`WritableComparator`** provides a default raw comparison implementation and a factory method for obtaining comparators associated with `WritableComparable` classes.

6. **`WritableComparator.get(IntWritable.class)`** obtains a comparator suitable for `IntWritable`. The returned comparator can compare either Java objects or their serialized representations.

**The central idea:** Hadoop needs to serialize intermediate keys and compare them during sorting. `WritableComparable` provides the basic capabilities, while `RawComparator` and `WritableComparator` provide mechanisms for performing those comparisons efficiently.
