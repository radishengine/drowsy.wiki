<http://fileformats.archiveteam.org/wiki/Gzip>

Main Type: `application/gzip` [✓](http://www.iana.org/assignments/media-types/application/gzip)

### Type Parameters
+ `from` ❌: The type name of the compressed data, percent-encoded if necessary.

### Splits to
One [[Gzip Header|Gzip#chunks]] (`chunk/gzip_header` ❌), followed by one DataSegment representing the uncompressed content of the file. The data type here will either be:
+ taken from the `from` [[type parameter|Gzip#type-parameters]], if specified
+ looked up from [[Central Dispatch|Central Dispatch#by-extension]] using the filename from the [[header|Gzip#chunks]], if the extension is listed
+ otherwise, `application/octet-stream`

# Chunks
Type: `chunk/gzip-header` ❌
