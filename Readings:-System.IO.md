**File and Stream I/O**

- File and stream I/O (input/output) refers to the transfer of data either to or from a storage medium. 
- System.IO namespaces contain types that enable reading and writing
- These namespaces also contain types that perform compression and decompression on files
- A file is an ordered and named collection of bytes that has persistent storage.

**Files and directories**

- Common file types
 
  - File - provides static methods for creating, copying, deleting, moving, and opening files, and helps create a FileStream object.

  - FileInfo - provides instance methods for creating, copying, deleting, moving, and opening files, and helps create a FileStream object.

  - Directory - provides static methods for creating, moving, and enumerating through directories and subdirectories.

  - DirectoryInfo - provides instance methods for creating, moving, and enumerating through directories and subdirectories.

  - Path - provides methods and properties for processing directory strings in a cross-platform manner.

**Streams**

- Stream supports reading and writing bytes

- Streams involve three fundamental operations:

  - Reading - transferring data from a stream into a data structure, such as an array of bytes.

  - Writing - transferring data to a stream from a data source.

  - Seeking - querying and modifying the current position within a stream.

- Here are some commonly used stream classes:

  - FileStream – for reading and writing to a file.

  - IsolatedStorageFileStream – for reading and writing to a file in isolated storage.

  - MemoryStream – for reading and writing to memory as the backing store.

  - BufferedStream – for improving performance of read and write operations.

  - NetworkStream – for reading and writing over network sockets.

  - PipeStream – for reading and writing over anonymous and named pipes.

  - CryptoStream – for linking data streams to cryptographic transformations.


**Readers and writers**

Readers and writers handle conversion of encoded data/characters so streams can complete tasks

-Here are some commonly used reader and writer classes:

  - BinaryReader and BinaryWriter – for reading and writing primitive data types as binary values.

  - StreamReader and StreamWriter – for reading and writing characters by using an encoding value to convert the characters to and from bytes.

  - StringReader and StringWriter – for reading and writing characters to and from strings.

  - TextReader and TextWriter – serve as the abstract base classes for other readers and writers that read and write characters and strings, but not binary data.

**Asynchronous I/O operations**

- Read/writing large amounts of data can be very resource intensive
- You should perform these tasks asynchronously if your application needs to remain responsive to the user.

**Compression** 

Compression refers to the process of reducing file size. 

- The following classes are frequently used when compressing and decompressing files and streams:

  - ZipArchive – for creating and retrieving entries in the zip archive.

  - ZipArchiveEntry – for representing a compressed file.

  - ZipFile – for creating, extracting, and opening a compressed package.

  - ZipFileExtensions – for creating and extracting entries in a compressed package.

  - DeflateStream – for compressing and decompressing streams using the Deflate algorithm.

  - GZipStream – for compressing and decompressing streams in gzip data format.

