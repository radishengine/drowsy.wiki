A **Volume** is a kind of container object intended to provide a sort of simplified "file system"-like interface, where there are objects (usually DataSegments) stored at "paths", and optionally associated with metadata.

# Paths
All Volumes use the same kind of normalized path strings internally. This form is percent-encoded strings separated by forward slashes `/`. So, you can create a normalized path string from an array of strings this way:

    var parts = ['Folder A', 'Folder B', 'Folder C', 'File.txt'];
    var path = parts.map(encodeURIComponent).join('/');
    // --> Folder%20A/Folder%20B/Folder%20C/File.txt

...and break one apart this way:

    var parts = parts.split('/').map(decodeURIComponent);

For convenience, you can use `Volume.splitPath(path)` and `Volume.joinPath(parts)` to do this.
