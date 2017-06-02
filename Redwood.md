# Components
- Backend
  - [dcc-storage](github.com/BD2KGenomics/dcc-storage) - Most storage system functionality exposed here
  - [dcc-metadata](github.com/BD2KGenomics/dcc-metadata) - Bundle metadata tracker (maps filename/bundle/etc. to uuid/s3 key)
  - [dcc-auth](github.com/BD2KGenomics/dcc-auth) - auth for redwood requests
- Client
  - [dcc-redwood-client](https://github.com/BD2KGenomics/dcc-redwood-client)

Each component is a Spring Boot java application packaged in a jar further packaged in a tar.gz file with the Tanuki Java Service Wrapper and extracted into end docker images. Look in each dcc-{storage|metadata|auth}-server/src/main/resources/application.yml for configuration properties, which can be overridden using [Spring external configuration](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html). The easiest way to do this for the redwood-storage-server is to edit _dcc-ops/redwood/conf/application.storage.properties_.

# Overview
The *auth-server* is essentially an OAuth2.0 server that grants and verifies *tokens* each created with a set of *scopes* of form "site.PROJECT.action". The auth-server tracks tokens in the *auth-db* (PostgreSQL). Users need an appropriately-scoped token to perform actions on *entities* (files) associated with a given *project*. The metadata-server keeps track of entities (files) with object-id, bundle-id (gnosId), filename in the *metadata-db* (MongoDB). New *bundles* (collections of entities with same bundle-id) must be registered with the metadata-server before they can be uploaded to S3. The *storage-server* federates access to S3 and exposes the primary storage-system functionality.

The *storage-client* is a command-line client for accessing the storage-server. The *metadata-client* is a command-line client for registering new bundles with the metadata-server. The *redwood-client* packages the storage-client and metadata-client into a docker image with a few convenience wrapper scripts.

# Administration Guide
The following should work on dev or prod redwood (as long as you use the right credentials--see _dcc-ops/redwood/.env_ once it's generate by the installer).

See the current projects tracked by redwood:
```
dcc-ops/redwood/cli/bin/redwood project list
```

Register a new project (e.g. _FOO_BAR_) for redwood to track:
```
dcc-ops/redwood/cli/bin/redwood project create FOO_BAR
```

Create an accessToken for a user (e.g. giving user _user@ucsc.edu_ upload/download permission on project _FOO_BAR_):
```
dcc-ops/redwood/cli/bin/redwood token create -u "user@ucsc.edu" -s "aws.FOO_BAR.upload aws.FOO_BAR.download"
```

List a user's (e.g. _user@ucsc.edu_'s) access tokens:
```
dcc-ops/redwood/cli/bin/redwood token list -u user@ucsc.edu
```

Revoke an accessToken (e.g. _ae335..._):
```
dcc-ops/redwood/cli/bin/redwood token revoke ae335944-37a6-43bb-b71c-7163eb9c2976
```

Revoke a user's (e.g. _beni_'s) access to all scopes:
```
curl -XDELETE http://localhost:8444/admin/scope/beni -u admin:secret
```

# Developer Guide
For developing dcc-storage, dcc-metadata, dcc-auth, or the redwood infrastructure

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

## Versions
Redwood in dev mode uses the latest SNAPSHOT version of the redwood server containers (this has to be updated each release). Redwood in prod mode uses the latest non-SNAPSHOT version of the redwood server containers (also updated each release, at least once dcc-ops is ready to use the new version)

## Dev vs. Prod
Redwood can be run in "dev" or "prod" mode (using _base.yml_ and either _dev.yml_ or _prod.yml_).

Dev mode opens ports on the redwood server containers where the server itself is listening (serving http) as well as remote debugging ports. Dev mode runs a _redwood-nginx_ container that proxies https requests to virtual hosts _{storage|metadata|auth}.redwood.io_ to the corresponding redwood server container. A self-signed certificate is used that accepts requests for _{storage|metadata|auth}.redwood.io_. It can was generated and can be regenerated (e.g. with new subjectAltNames) from [dcc-ops/common/ssldev](https://github.com/BD2KGenomics/dcc-ops/tree/develop/common/ssldev). However, you'll have to add the new certificate to the redwood-client dev truststore.

Prod mode adds containers that do daily automatic backup and adds environment variables to signal to the _core-nginx-letsencrypt-companion_ container to obtain the appropriate ssl certificates for each redwood subdomain.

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

### redwood-auth-db
Access tokens and scope storage

Simple connection:
```
docker exec -it dcc-auth-db psql -Upostgres -d dcc
```

User scopes are stored in the authorities table.
```
select * from authorities;
```

OAuth Client information (id, password, scopes, etc) is stored in the oauth_client_details table.
```
select * from oauth_client_details;
```

## A note on credentials
This guide assumes the default development credentials for the different principals at play in the auth service. These prinicipals, credentials, and their definition locations are listed here.
  - Postgres (dcc-auth-db)
    - Database Admin User
      - Username: postgres (default for postgres image)
      - Password: password (POSTGRES_PASSWORD environment variable of dcc-auth-db container as defined in docker-compose.yml)
      - Used for connecting to postgres
- Auth Service
  - Auth Service Admin
    - Username: admin (security.user.name property in dcc-auth-server/src/main/resources/application.yml)
    - Password: secret (security.user.password property in dcc-auth-server/src/main/resources/application.yml)
    - Used for making calls to all admin endpoints of auth-server (/admin/* endpoints)
  - Auth OAuth Management Client
    - Username: mgmt (defined in postgres://dcc/users:username and postgres://dcc/oauth_client_details:client_id and 
    - initialized via dcc-auth-db/auth-schema-postgresql.sql)
    - Password: pass (defined in postgres://dcc/users:password and postgres://dcc/oauth_client_details:client_secret and 
    - initialized via dcc-auth-db/auth-schema-postgresql.sql)
    - Used as credentials of OAuth client for making oauth calls to auth-server (/oauth/* endpoints)

## Release Process

You should follow the hubflow release process.

Once all tests pass and the code is ready for release, update the project version by running `./mvnw versions:set -DnewVersion=r1.2.3` (replace 'r1.2.3' as appropriate). This should be committed on the release branch just before finishing the release.

Then finish the release with hubflow and update the project version to the next SNAPSHOT (e.g. `./mvnw versions:set -DnewVersion=r1.2.4-SNAPSHOT` with 'r1.2.4' replaced as appropriate).

### Version Numbers
Version numbers are prefixed by an 'r' to distinguish them from ICGC builds. Try to follow semantic versioning.
