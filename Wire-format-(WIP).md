This document describes the binary format that Bebop encodes into and out of (the bytes that go “over the wire”).

# Values
First, let's look at how the values inside messages are encoded.

## Numbers
Integer types are encoded little-endian, using a fixed number of bytes. For example, the `uint16` value 10 is represented on the wire as `0a 00`.

Floating point numbers are also little-endian, encoded in the usual [IEEE 754](https://en.wikipedia.org/wiki/IEEE_754) format.

A `bool` is either `00` (representing false) or `01` (representing true).

## Strings
Strings are encoded as UTF-8 byte streams, prefixed with their length in bytes as a `uint32`.

# Records
Recall that a “record” is either a **struct** or a **message**. Encode and decode methods are generated for all records. The wire format is a little different between structs and messages:

## Structs

The layout of a **struct** consists of a straightforward concatenation of its fields. The fields don't have indices, because structs are never supposed to have new fields added or get old fields deprecated.

## Messages
The layout of a **message** consists of a `uint32` length, followed by a “body” of that many bytes.

The body consists of all the present fields, prefixed with their field indices as single bytes. Finally, the field index byte `0` indicates the end of the message.