A **Volume** is a kind of container object intended to provide a sort of simplified "file system"-like interface, where there are objects (usually DataSegments) stored at "paths", and optionally associated with metadata.

# Paths
All Volumes use the same kind of normalized path strings internally. This form is percent-encoded strings separated by forward slashes `/`. So, you can create a normalized path string from an array of strings this way:

    var pathParts = ['Folder A', 'Folder B', 'Folder C', 'File.txt'];
    var path = pathParts.map(encodeURIComponent).join('/');
    // --> Folder%20A/Folder%20B/Folder%20C/File.txt

...and you can reverse the process this way:

    var path = '1/2/3';
    var partParts = path.split('/').map(decodeURIComponent);
    // --> ['1', '2', '3']

For convenience, you can use `Volume.splitPath(path)` and `Volume.joinPath(parts)` to do this.

Note that since they get percent-encoded, the parts of a path can contain any character, including new-line characters, the `/` character, the null `\0` character, etc. Since space characters are encoded, a normalized path string can be used as a valid HTML5 element id.