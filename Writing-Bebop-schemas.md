Bebop schemas are written in the custom Bebop Schema Language, which this page documents.

# Syntax

A Bebop schema consists of a series of **definitions**, each introduced by a keyword, followed by a name and a description in curly braces. Here is an example schema, demonstrating the three kinds of definition Bebop accepts: 

```c
enum Instrument {
    Sax = 0;
    Trumpet = 1;
    Clarinet = 2;
}

struct Performer {
    string name;
    Instrument plays;
}

message Song {
    string title = 1;
    uint16 year = 2;
    Performer[] performers = 3;
}
```

Let's go over each of these.

1. An `enum` defines a type that acts as a wrapper around `uint32`, with certain named constants, each having a corresponding underlying integer value. It is used much like an `enum` in C.
   1. Unlike in C, all constants must be explicitly given an integer literal value.
   1. You should never remove a constant from an `enum` definition. Instead, put `[deprecated("reason here")]` in front of the name.
   1. You're free to add new constants to an `enum` at any point in the future.

1. A `struct` defines an aggregation of "fields", containing typed values in a fixed order. All values are always present. It is used much like a `struct` in C.
   1. The binary representation of a `struct` is simply that of all field values in order.
   1. When you define a `struct`, you're promising to never add or remove fields from it.  
      (If this turns out to be necessary, you'll have to define a `struct MyStructV2` and deprecate the old `struct MyStruct`.)

1. A `message` defines an indexed aggregation of fields containing typed values, each of which may be absent.
   1. In the binary representation of a `message`, the message is prefixed with its length, and each field is prefixed with its index.
   1. It's okay to add fields to a `message` with new indices later — in fact, this is the whole point of `message`. When an unrecognized field index is encountered in the process of decoding a `message`, it is skipped over.