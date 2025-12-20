There  are 4 categories of MongoDB tools:
- Import and export tools
- Backup and restore tools
- Diagnostic tools
- GridFS tools

>MongoDB Tools can also work with Atlas too!
## Backup tools: mongodump
- used to backup contents of a smaller cluster
- suited for transfer of data from one cluster to another
- creates files BSON files that are stored in "dump" directory
- not suitable for larger deployments or sophisticated recovery needs
- can be used with standalone and replica sets, but CANNOT be used with sharded clusters
- handles network partitions poorly
- limited support for point-in-time restores
- does not contain index data (but saves index definition, so they can be rebuilt on restore)

For *prod* deployments it is recommended to use the following tools for backup:
- MongoDB Atlas
- MongoDB Cloud Manager
- MongoDB OpsManager

#### Syntax
```
mongodump <options> <connection-string>
```

#### Useful options
- `--out` - custom output directory
- `--db` - limits backup to one db instead of entire cluster
- `--collections` - further limits the backup to a single collection
- `--readPreference` - reduce the pressure on primary, not using the primary can result in stale data
- `--gzip` - compresses the data
- `--archive` - collapses everything into a single file instead of a set of files / stream to `stdout` on Linux (if filename arg is omitted)
- `--oplog` - captures incoming write operations during backup, produces additional BSON file (only works when dumping *entire* cluster)
#### How to use
- *find* privilage is required for each db to back up

## Restore tools: mongorestore
- loads data from a dump created with *mongodump* utility to  cluster
- as well as *mongodump*, CANNOT be used on sharded clusters
- version compatibility between *source cluster* and *target cluster* (otherwise data might be lost)
- version compatibility between *mongodump* and *mongorestore*
- as well as *mongodump*, *mongorestore* handles network partitions poorly
- does not pick up where it left off on restart
- limited support for point-in-time restores
- will NOT update matching documents, but will *insert* new ones
- does not restore *system.profile* collection
- can trigger index builds

#### Syntax
```
mongorestore <options> <connection-string> <directory or file to restore>
```

#### Options
- `--nsInclude`
- `--nsExclude`
- `--drop` - removes matching collections from the target db before reloading them (docs will get new `_id`)
- `--noIndexRestore` - prevents rebuilding of indexes
- `--writeConcern` - durability requirements for the restore (*majority* by default)
- `--gzip` - tells *mongorestore* that the data was compressed by *mongodump*
- `--archive` - tells *mongorestore* that the source is a single file and not the directory
- `--oplogReplay` - provides replica sets with a point-in-time restore options / searches for oplog data in the source / applies it to the target after restoring docs

#### How to use
If *authentications* is enabled:
- *restore* role recommended
- *dbAdmin* or *dbAdmingDatabase* role if:
	- backup includes *system.profile* collection (anyways, will not be restored)
	- *oplogReplay* is used

## Export tools: mongoexport
- export data from a MongoDB collection to a *JSON* or *CSV* text file
- can be used on standalone, replica sets and even sharded deployments
- converts from BSON to a text format (type info can be lost during the conversion, depending on format)
- it is recommended to export to JSON in *canonical mode* to preserve BSON data types
- file names with `$` prefix or containing a `.`  are NOT supported

#### Syntax
```
mongoexport <options> <connection-string>
```

#### Options
- `--collection` - is *required*, determines the set of docs to be exported
- `--type` - specifies output format (by default JSON v2.0, relaxed format)
- `--out` - file to use for export (by default, *mongoexport* writes to a `stdout`, which is useful for streaming for further processing)
- `--jsonFormat` - determines type fidelity for the export file, can be *relaxed* (convert rich dts to more relaxed dts) or *canonical* (preserves all rich dts)
- `--query` - acts like a filter, must be enclosed in *single quotation marks*

#### How to use it
If *authentication* is enabled:
- requires *read* access to a source db

## Import tools: mongoimport
- used to import data from other systems to MongoDB
- loads data from JSON, CSV, or TSV text files
- can be used on standalone, replica sets and sharded cluster deployments
- supports only data files that are UTF-8 encoded
- the version of *mongoimport* should match the version of *mongoexport*
- JSON files should be extended JSON v2.0 format, canonical or relaxed
- uses batching to load data efficiently (inserts data in chunks)
- docs prefixed with `$` or containing `.` are not supported

#### Syntax
```
mongoimport <options> <connection-string> <file>
```

#### Options
- `--db` - target db, can be specified as a separate argument, or as a part of connection string
- `--collection` - collection where docs will be manipulated (if not provided, the collection will be names after the text file - extension)
- `--type` - input format (automatically uses JSON)
- `--mode` - how doc collision is handled (insert / upsert / merge / delete), *insert* by default
- `--upsertFields` - specify fields to uniquely identify docs (only when using upsert, merge, or delete modes)
- `--drop` - eliminate and recreate target collection
- `--file` - location and name of the source file

#### How to use
If *authentication* is enabled requires the user to have *readWrite* access to the target db

## Diagnostic tools
### mongostat
- provides *real time view* of a currently running MongoDB instance
- prints *basic server statistic* (operation breakdown, MongoDB memory stats, lock queues, connections)
- used to get a *quick overview* of a deployment status
It is strongly recommended to use other monitoring tools:
- Cloud manager
- MongoDB Atlas Real-Time Performance Panel
- Third party monitoring tools
They partially rely on *mongostat*, but provide a more comprehensive view on the deployment

#### Syntax
```
mongostat <options> <connection-string> [polling interval in seconds]
```

#### Options
- `--o` - specifies fields we want to include (output will include only the specified fields). It also enables us to use the following methods:
	- `.diff()`
	- `.rate()`
- `--O` - standard output of *mongostat*, with additional fields included
- `--rowcount` - limits the number of rows displayed

#### How to use
If *authentication* is enabled, requires *clusterMonitor* role.

### mongotop
- helps to monitor how much time MongoDB instance spends reading and writing data (per collection)
- outputs a list of all the active collections in the db, with the *time* spend on *reads*, *writes*, and in total within the *polling interval*.
- helps to monitor the *traffic* within the collection
- provides insights into the most effective operations
- helps to identify potential performance issues and bottlenecks

> if *authentication* is enabled, requires *serverStatus and top privileges* (*clusterMonitor* role)

#### Syntax
```
mongotop <options> <connection-string> <polling interval in seconds>
```

#### Options
- `--rowcount` - limits the number of rows displayed
- `--json` - returns output in JSON format, returns the number of operations that happened during the polling interval

### bsondump
- convert BSON files into human readable formats
- can be used to diagnose issues that might arise when using *mongorestore*
- is used **strictly** for *inspecting* BSON files

#### Syntax
```
bsondump <options> <source_file>
```

#### Options
- `--outFile` - by default *bsondump* outputs to `stdout`, but we can specify an output file too
- `--pretty` - outputs docs in pretty printed format
- `--type` - set to *JSON* by default, can be set to *debug* for debugging purposes (the output will include debugging info for each object)

### GridFS
- allows to store, retrieve and manage files in a database
- is a specification for storing files in a MongoDB database
- files of any size are supported (was initially created for files bigger than 16 KB)
- consists of *GridFS store* with *fs.files* collection and *fs.chunks* collection

#### mongofiles
*mongofiles* is a utility that provides an interface between objects stored in your local file system and GridFS.

Specific *commands* for mongofiles are:
- put \<filename\> - uploads a file from a local file system to GridFS store
- get \<filename\> - downloads a file to the local system
- delete \<filename\> - deletes a file from GridFS store  
- list - lists all the files in GridFS store
- search \<string\> - searches for the file that matches a string

> It does NOT support *multi-document transactions*. Also you cannot query the content of the file.

##### Syntax
```
mongofile <options> <connection_string> <command> <filename or _id>
```

> *mongofiles* requires **read** role when using *list*, *search* and *get* commands and **readWrite** role for *put* and *delete* commands

##### Options
- `--db` - name of the db to be used as *GridFS store*
- `--local` - local file system name of a file for *get* and *put* operations
- `--replace` - used with *put*, replaces GridFS objects with local files
- `--writeConcern` 
- `--readPreference`