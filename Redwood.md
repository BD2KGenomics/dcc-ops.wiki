# Components
- Backend
  - [dcc-storage](github.com/BD2KGenomics/dcc-storage) - Most storage system functionality exposed here
  - [dcc-metadata](github.com/BD2KGenomics/dcc-metadata) - Bundle metadata tracker (maps filename/bundle/etc. to uuid/s3 key)
  - [dcc-auth](github.com/BD2KGenomics/dcc-auth) - auth for redwood requests
- Client
  - [dcc-redwood-client](https://github.com/BD2KGenomics/dcc-redwood-client)

_Note:_ while dcc-metadata-indexer plays a role in the function of redwood, it is not part of dcc-ops/redwood compose setup.

# Developer Guide
For developing dcc-storage, dcc-metadata, dcc-auth, or the redwood glue.

## Build Process
Each constituent redwood server is built into a docker image from one of the above git repositories:
- [redwood-storage-server](https://quay.io/repository/ucsc_cgl/redwood-storage-server) is built from dcc-storage
- [redwood-metadata-server](https://quay.io/repository/ucsc_cgl/redwood-metadata-server) is built from dcc-metadata
- [redwood-auth-server](https://quay.io/repository/ucsc_cgl/redwood-auth-server) is built from dcc-auth

To build one of the redwood servers, check out the corresponding git repository. Then, from the project root:
```
./mvnw
```

That builds a tar archive and docker image of the server. For example, in dcc-storage server _dcc-storage-server/target/dcc-storage-server-*-dist.tar.gz_ and a _quay.io/ucsc_cgl/redwood-storage-server:VERSION_ docker image will be built.

The docker image and tar archive are tagged with the the project version as defined in _pom.xml_.

## Debugging
You can remote debug the redwood servers as they run in the docker container.

To do this, `exec` into the container, `cd $(which dcc-storage-server)/../conf`, edit the _wrapper.conf_ file to specify java remote debugging options (_-agentlib:jdwp=transport=dt_socket,server=y,address=8000,suspend=n_), and restart the java process with `dcc-storage-server restart`. Similar steps work for _dcc-auth_ and _dcc-metadata_.

Then check _dcc-ops/redwood/dev.yml_ to see which host port maps to the container's port 8000 and start a remote debugging session in your ide pointing to that port.

## Inspect the databases
All redwood state is stored in the configured S3 bucket, the redwood-auth-db, and the redwood-metadata-db

### redwood-metadata-db
MongoDB instance that tracks bundle id, file id, filename, etc.

Simple connection:
```
$ docker exec -it redwood-metadata-db mongo dcc-metadata
```

Find all records for a particular bundle_id (e.g. _efa..._):
```
> db.Entity.find({gnosId:{$eq: 'efac875b-faf5-5e0d-b778-0ef411b81cad'}}).limit(10)
```

## Release Process

You should follow the hubflow release process.

Once all tests pass and the code is ready for release, update the project version by running `./mvnw versions:set -DnewVersion=1.2.3` (replace '1.2.3' as appropriate). This should be committed on the release branch just before finishing the release.

Then finish the release with hubflow and update the project version to the next SNAPSHOT (e.g. `./mvnw versions:set -DnewVersion=1.2.4-SNAPSHOT` with '1.2.4' replaced as appropriate).