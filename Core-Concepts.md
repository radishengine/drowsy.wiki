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

# Data Type Handler
A **Data Type Handler** is an object associated with a specific [[Data Type Name|Core Concepts#data-type-name]] (note: Data Type _Name_, not the full Descriptor) that defines custom data operations associated with that type.

The main operations are:
+ get a Data Type Capabilities Object for this Data Type
+ get a Data Type Capabilities Object for a full Data Descriptor (i.e. with parameters), where the Data Type Name must be the same as the one associated with this Data Type Handler
+ for one of the entries listed on a Capabilities Object, perform that data operation on a given [[Data Segment|Core Concepts#data-segment]] (that has the right data type)

# Data Segment
A **Data Segment** is an object that represents a stream of bytes. Each Data Segment has an assigned [[Data Type|Core Components#data-types]], a minimum length (which may be zero) and a maximum length (which may be infinite).

There are two kinds of Data Segment functionality, "generic" and "specific" functionality.

The "generic" functionality:
+ get the actual bytes, in [ArrayBuffer](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer)-based form
+ create a new Data Segment from part of this Data Segment, assigning it its own Data Type

The "specific" functionality relies on the [[Data Type Handler|Core Concepts#data-type-handler]] for this Segment's Data Type:
+ [[splitting|Core Concepts#splitting-a-data-segment]] the DataSegment

## Splitting a Data Segment
**Splitting** is an operation that turns one DataSegment into a stream of component DataSegments.

This is a **multi-purpose** operation, that covers several distinct use-cases:
+ Retrieve each chunk of a "chunk stream"-based format
+ Disambiguate a file or piece of data that could be one of a number of things  
(Or even several of them, at once: you might get multiple "overlapping" DataSegments that cover the same raw data, interpreted in different ways.)
+ Get a DataSegment representing the original data from a compressed, encrypted or otherwise encoded DataSegment  
**Note:** At the time that you receive a decoded DataSegment object, the actual decoding process may not have completed (or even started) yet. That's why it is said to be a DataSegment *representing* (and not *containing*) the original data. If you want to get something that definitely *contains* the entire original data, decoded as quickly as possible, the best way is probably to use `.getBlob().then(...)`
+ For data that is not technically compressed but is tightly-packed (e.g. bitplanes), provide an expanded, byte-aligned alternate version that is easier to deal with  
For example: In a 16-color image where each palette entry's RGB values are packed as 5:6:5 bits, and the pixel data packs 2 pixels into every byte, provide alternate versions of the palette and pixel data where each RGB component and every pixel gets its own byte.
+ For data that directly represents certain basic kinds of media (e.g. a static image, a sound, a text document), a converted **"browser-ready"** version should be provided wherever possible (see [[Browser-Ready Types]]), as well as the "raw" original form
