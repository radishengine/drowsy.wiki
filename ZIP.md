<http://fileformats.archiveteam.org/wiki/ZIP>

Main Type: `application/zip` [&#x2713;](http://www.iana.org/assignments/media-types/application/zip)  
Extension: `.zip`  

### Type Parameters
+ `x-join-parts`❌ _(optional)_: If this is a multi-part archive that has been joined together, this will be a comma-separated list of byte lengths for each part of the file, in order.

### Splits to
If this is a **single-part** archive:
+ [[ZIP Chunks|ZIP#Chunks]] (`chunk/zip` ❌)

If this is the **final** part of a **multi-part** archive:
+ `application/x-joinable; to=application/zip; order=[number]; final=true` ❌  
_(...where_ `[number]` _will be the total number of parts in the archive, minus 1.)_

### Join Extensions
+ `.z00`: `application/x-joinable; to=application/zip; order=0`
+ `.z01`: `application/x-joinable; to=application/zip; order=1`
+ _(...)_
+ `.z99`: `application/x-joinable; to=application/zip; order=99`

# Chunks
Chunk Type: `chunk/zip` ❌

Use the `which` parameter to determine the chunk subtype:

## Chunk: `trailer`

## Chunk: `central`

## Chunk: `local`
