This page is an attempt to summarize the core concepts used by this project.

_Intended as a starting-point for understanding the project on a technical level, maintainers should aim to keep this page up-to-date, and also to avoid a level of detail here that would be better suited to a dedicated page._

# Data Type

## Data Type Descriptor String
A **Data Type Descriptor String** is a string of the form:
+ `category/subtype`
+ `category/subtype; param=value`
+ `category/subtype; param="quoted value"`
+ `category/subtype; param1=value1; param2=value2; param3=value3` _(...and so on)_

Data Type Descriptor Strings must be all lower-case 7-bit ASCII characters, with no new-line characters and no control-code characters. To encode any characters that do not fit within these restrictions, **percent-encoding** must be used. This encoding should only be applied to the parameters, **not** the `category/subtype` part, which should always be plain unescaped lower-case 7-bit ASCII.

## Data Type Name
The **Data Type Name** is the first part of a [[Data Type Descriptor String|Core Concepts#data-type-descriptor-string]] in the form `category/subtype`, ignoring any semicolon-separated parameters that may come after it.

## Data Type Descriptor Object
A **Data Type Descriptor** is an immutable object that represents a [[Data Type Descriptor String|Core Concepts#data-type-descriptor-string]], providing automatic handling of the percent-encoding, parameter splitting etc.

The main operations are:
+ to parse an Descriptor Object from a Descriptor String (and optionally, an Object of extra parameters to add)
+ to extract the component parts of the descriptor as strings
+ to get the entire Descriptor String for a Descriptor Object

## Data Type Filter Object
A **Data Type Filter** is an immutable object that represents a **range** of Data Type Descriptors. For example, a filter might represent every Data Type Descriptor within a certain `category/`.

The main functionality of a Data Type Filter is to test whether a given descriptor (which may be a Descriptor String or a Descriptor Object) is within that range.

Every Data Type Descriptor Object can itself be used directly as a Data Type Filter, that happen to represent a range of only one data type.

## Data Type Dispatch
A **Data Type Dispatch** is a mapping from some external data type identifier to a [[Data Type Descriptor|Core Concepts#data-type-descriptor]]. The obvious example is a general mapping for file name extensions (`.txt`, `.jpg` etc.) to their most likely data type, but there are also domain-specific mappings.

## Data Type Capabilities Object
A Data Type Capabilities Object is a plain object associated with a Data Type. Each assigned property maps the name of a data-processing operation to value `true` if this operation is possible for that Data Type, and `false` if not. The object also might simply have no property at all for a particular operation, this should be treated the same as if it was set `false`.

## Data Type Handler
A **Data Type Handler** is an object associated with a specific [[Data Type Name|Core Concepts#data-type-name]] (note: Data Type _Name_, not the full Descriptor) that defines custom data operations associated with that type.

The main operations are:
+ get a Data Type Capabilities Object for this Data Type
+ get a Data Type Capabilities Object for a full Data Descriptor (i.e. with parameters), where the Data Type Name must be the same as the one associated with this Data Type Handler
+ for one of the entries listed on a Capabilities Object, perform that data operation on a given [[Data Segment|Core Concepts#data-segment]] that has an appropriate data type

# Data Segment
A **Data Segment** is an object that represents a stream of bytes.

Each Data Segment has an assigned [[Data Type|Core Concepts#data-type]], a minimum length (which may be zero) and a maximum length (which may be infinite).

The default Data Type is `application/octet-stream`.

There are two kinds of Data Segment functionality: **generic** and **specific**.

## Generic Data Segment Functionality
The main operations:
+ get actual bytes from the stream, in [ArrayBuffer](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer)-based form
+ create a new Data Segment from part of this Data Segment (assigning it its own Data Type)

## Specific Data Segment Functionality
Specific functionality relies on there being a [[Data Type Handler|Core Concepts#data-type-handler]] registered for this Segment's assigned Data Type, and also requires that this Data Type Handler must state (via a Data Type Capabilities object) that *this* particular operation is supported.
+ [[splitting|Core Concepts#splitting-a-data-segment]] the Data Segment

## Splitting a Data Segment
**Splitting** is an operation that turns one Data Segment into a stream of component Data Segments.

You can optionally specify a [[Data Type Filter|Core Concepts#data-type-filter]] to specify what you are interested in getting out of the split. The Data Type Handler has access to this filter object, and can make decisions based on it. For example, it might skip over whole parts of the file if it can tell there's nothing there that would be accepted by the filter.

This is a **multi-purpose** operation, that covers several distinct use-cases:

### Chunk Stream Splitting
Retrieve each chunk of a "chunk stream"-based format.

### Splitting to Disambiguate
Disambiguate a file or piece of data that could be one of a number of things. (Or even several of them, at once: you might get multiple "overlapping" Data Segments that cover the same raw data, interpreted in different ways.)

### Splitting to Decode
If this Data Segment represents a compressed, encrypted or otherwise-encoded data stream, splitting it should yield the original, decoded data.

Unless the original data type is unknown, an encoded Segment should include the Type Descriptor String for the original data in a parameter called `encoded`.

### Splitting to Normalize
For data that is not technically compressed but is tightly-packed (e.g. bitplanes), provide an expanded, byte-aligned alternate version that is easier to deal with.

For example: In a 16-color image where each palette entry's RGB values are packed as 5:6:5 bits, and the pixel data packs 2 pixels into every byte, provide alternate versions of the palette and pixel data where each RGB component and every pixel gets its own byte.

For data that directly represents certain basic kinds of media (e.g. a static image, a sound, a text document), a converted **"browser-ready"** version should be provided wherever possible (see [[Browser-Ready Types]]), as well as the "raw" original form.

# Volume
A **Volume** is a data structure that maintains a collated list of Volume Paths, and associates values with them.

The main operations are:
+ **put** a [[Data Segment|Core Concepts#data-segment]] at a given path
+ **set** a metadata value (e.g. a timestamp) on a given path
+ **get** a [[Data Segment]] at a given path
+ **get** a metadata value for a given path
+ **list** paths

## Volume Path
The normalized form of a Volume Path is an Array of one or more **Path Parts**.

### Volume Path Part
Any non-zero-length String value is a valid Path Part.

### Volume Path Set
A **Volume Path Set** represents a set of possible paths.

Each Path Set is an Array that contains:
+ _optional:_ a series of **Path Parts**, indicating the **root subfolder** that the set is contained in
+ the **Name Interval String**, which is either:
  + a Path Part that is "less than" the corresponding part of any path in the set
  + the _empty string_ `''`, which is not a valid Path Part, and is automatically considered "less than" every valid Path Part
+ the **Minimum Depth**: number of additional levels of subdirectory that **must** be present for paths in the set.  
This number must be at least `1`, and cannot be `Infinity` or `NaN`.
+ the **Maximum Depth**: number of additional levels of subdirectory that are allowed.  
This number may be `Infinity`, and if it is `0` then this is an empty set. The number should not be negative or `NaN`.

Path Set Examples:
+ `['', 1, Infinity]`: the set of all possible paths
+ `['', 1, 0]`: the empty set
+ `['', 1, 1]`: the set of paths at the root level only, no subdirectories
+ `['j', 1, 1]`: the set of paths at the root level which have a name that is "greater-than" `j`. For example, ignoring paths that don't begin with a lower-case letter:
  + no paths that begin with letter `a` through letter `i`
  + all paths that begin with `j` **except** the case of a single `'j'` on its own
  + all paths that begin with letter `k` through letter `z`
+ `['subdir', '', 1, Infinity]`: the set of all paths within `subdir/`

You can differentiate between a valid path and a valid path set with:

   (typeof pathOrSet[pathOrSet.length-1] === 'number')

### Volume Path Encoding
Every Volume provides methods to encode its paths into Strings. By default, this is done by encoding each Part, and then joining the encoded Parts with `/` forward slashes.

### Volume Path Part Encoding
The default encoding for a Path Part is:
+ if it is a String value, percent-encode it using `encodeURIComponent()`
+ if it is the Boolean value `true`, use the `?` question mark character

### Volume Path Part Collation
Every Volume must have a **Collation Function** that is specified when the Volume is created, and must not change once the Volume is initialized.

The Collation Function is a string comparison function that takes two string arguments `a` and `b`, and returns:
+ a **negative number** if `a < b`
+ a **positive number** if `a > b`
+ **zero** if `a === b`

The default Collation Function is based on comparing strings using the standard JavaScript comparison operators. This means that by default a Volume uses **case-sensitive** paths. To create a Collation Function that is case-insensitive, it is recommended to look at [String.prototype.localeCompare()](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare) (which also optionally provides number-aware string sorting, so for example `'2' < '10'`).

## Sealing a Volume
A Volume, or part of a Volume, can be **sealed** to indicate that all entries have now been added and there's definitely no more coming. This is important to do so that any pending listeners that are waiting for a certain file to arrive can be sat down and told the bad news.

## Attaching a Volume to a Volume
A Volume can be **attached** to another at a given path. This means that accesses on the containing volume that begin with this path will be transparently handled by the attached volume instead, which will only see the part of the path after the prefix part is removed.

Attaching will fail if there are any existing paths that would be "hidden" by this.
