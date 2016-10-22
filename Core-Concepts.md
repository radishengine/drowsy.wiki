This page is an attempt to summarize the core concepts of the project.

_Intended as a starting-point for understanding the project on a technical level, maintainers should aim to keep this page up-to-date, and also, to avoid a high level of detail: keep it brief here, and expand on the concept in further page(s)._

# Format
A **Format** describes a way to interpret a stream of bytes, giving structure and context to what would otherwise be just a long list of numbers.

## Format Descriptor String
A **Format Descriptor String** is a string of the form:
+ `'category/subtype'`
+ `'category/subtype; param=value'`
+ `'category/subtype; param="quoted value"'`
+ `'category/subtype; param1=value1; param2=value2; param3=value3'` _(...and so on)_

Descriptor strings must be all lower-case, 7-bit ASCII characters, with no new-line characters and no unprintable characters. To encode any characters that do not fit within these restrictions, **percent-encoding** must be used. This encoding should only be applied to the parameters, **not** the `category/subtype` part, which should always be plain unescaped lower-case 7-bit ASCII.

## Format Name
The **Format Name** is the first part of a [[Format Descriptor String|Core Concepts#format-descriptor-string]] of the form `'category/subtype'`, without any of the semicolon-separated parameters that may come after it in the full descriptor.

## Format Descriptor Object
A **Format Descriptor Object** is an object that represents a [[Format Descriptor String|Core Concepts#format-descriptor-string]], providing automatic handling of parameter encoding, etc.

The main operations are:
+ to parse a descriptor object from a format descriptor string
+ to parse a descriptor object from a format name and a parameters Object
+ to turn a descriptor object into a format descriptor string
+ to easily extract the descriptor's component parts: category, subtype, parameter(s)

## Format Filter
A **Format Filter** is an object that represents a **range** of format descriptors. For example, a filter might represent any format in a particular category.

The main functionality of a filter is to test whether a given descriptor (as a [[string|Core Concepts#format-descriptor-string]] or an [[object|Core Concepts#format-descriptor-object]]) is within that range.

Every format descriptor object is also automatically a kind of filter, one that happens to represent a range of one format.

## Format Dispatch
A **Format Dispatch** is a mapping from some external format identifier to a [[format descriptor|Core Concepts#data-type-descriptor]].

The obvious example is a mapping for filename extensions (`.txt`, `.gif` etc.) but it should not be assumed that this is the only one.

## Format Operation
A **Format Operation** describes a kind of data-processing functionality that has a common interface across every format where it makes sense to perform this kind of functionality, but every format that does so needs to have its own custom-written implementation.

### Format Operation: Split
**Splitting** is an operation that turns one block of data into a stream of component blocks of data.

You can optionally specify a [[Data Type Filter|Core Concepts#data-type-filter]] to specify what you are interested in getting out of the split. The Data Type Handler has access to this filter object, and can make decisions based on it. For example, it might skip over whole parts of the file if it can tell there's nothing there that would be accepted by the filter.

This is a **multi-purpose** operation, that covers several distinct use-cases:

+ Retrieve each chunk of a "chunk stream"-based format.
+ Disambiguate a file or piece of data that could be one of a number of things. (Or even several of them, at once: you might get multiple "overlapping" Data Segments that cover the same raw data, interpreted in different ways.)
+ If this Data Segment represents a compressed, encrypted or otherwise-encoded data stream, splitting it should yield the original, decoded data.  
Unless the original data type is unknown, an encoded Segment should include the Type Descriptor String for the original data in a parameter called `encoded`.
+ For data that is not technically compressed but is tightly-packed (e.g. bitplanes), provide an expanded, byte-aligned alternate version that is easier to deal with.  
For example: In a 16-color image where each palette entry's RGB values are packed as 5:6:5 bits, and the pixel data packs 2 pixels into every byte, provide alternate versions of the palette and pixel data where each RGB component and every pixel gets its own byte.  
For data that directly represents certain basic kinds of media (e.g. a static image, a sound, a text document), a converted **"browser-ready"** version should be provided wherever possible (see [[Browser-Ready Types]]), as well as the "raw" original form.

## Format Capabilities Object
A **Format Capabilities Object** is an object associated with a format that describes which operations are available for that format, and details about them.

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

# Volume
A **Volume** is a data structure that maintains a collated list of paths, and associates values with them (typically a Data Segment, and then maybe some additional metadata values, like a timestamp).

## Volume Listener
A **Volume Listener** is a notification mechanism that lets code hook into future events on a certain Volume.

Listeners are most often used to:
+ wait for a specific file that is expected to be eventually exist at a certain path, but may not be there yet
+ list all current and future files, either across the entire volume or within a certain subdirectory

## Volume Path
The normalized form of a Volume Path is an Array of one or more **Path Parts**.

### Volume Path Part
Any non-zero-length String value is a valid Path Part.

### Volume Path Set
A **Volume Path Set** represents a set of possible paths that:
+ are contained within a certain subdirectory (if not the root directory)
+ _(optionally)_ would come "after" a reference-point within that directory, according to the Volume Collation rules
+ are within a minimum and maximum number of additional subdirectory levels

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
A Volume (or part of a Volume, specified by a Path Set) can be **sealed** to indicate that all entries have now been added and there's definitely no more coming. This is important to do so that any pending listeners that are waiting for a certain file to arrive can be sat down and told the bad news.

## Attaching a Volume to a Volume
A Volume can be **attached** to another at a given path. This means that accesses on the containing volume that begin with this path will be transparently handled by the attached volume instead, which will only see the part of the path after the prefix part is removed.

Attaching will fail if there are any existing paths that would be "hidden" by this.
