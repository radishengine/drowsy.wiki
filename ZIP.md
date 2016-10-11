<http://fileformats.archiveteam.org/wiki/ZIP>

Main Type: `application/zip` [&#x2713;](http://www.iana.org/assignments/media-types/application/zip)  
Extension: `.zip`  

### Parameters
+ `x-join-parts`❌ _(optional)_: If this is a multi-part archive that has been joined together, this will be a comma-separated list of offsets for each parts of the file, in order. There must be the same number of offsets as parts.

### Splits to
+ [[ZIP Chunks|ZIP#Chunks]] (`chunk/zip` ❌)
+ `application/x-joinable; to=application/zip; order=last` ❌ _(if this is the last part of a multi-part archive, this will be the only thing split from it)_

### Join Extensions
+ `.z00`: `application/x-joinable; to=application/zip; order=0`
+ `.z01`: `application/x-joinable; to=application/zip; order=1`
+ _(...)_
+ `.z99`: `application/x-joinable; to=application/zip; order=99`

# Chunks
Chunk Type: `chunk/zip` ❌

Use the `which` parameter to determine the chunk subtype:

### Chunk: `trailer`

### Chunk: `central`

### Chunk: `local`
