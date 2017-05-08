The Commons module contains a reverse proxy (_common-nginx_) that does SSL termination and proxies to service containers. Commons automatically acquires and renews LetsEncrypt certificates. All external requests to the Analysis Core pass through the common reverse proxy.

The reverse proxy is based off of [jwilder/nginx-proxy](https://github.com/jwilder/nginx-proxy) and LetsEncrypt certificates are managed by [jrcs/docker-letsencrypt-nginx-proxy-companion](https://github.com/JrCs/docker-letsencrypt-nginx-proxy-companion). Consult the original projects for details.

## Add a proxied service
To expose a new service (served as http from your service container), add your container to the _core-public_ (external) docker network and add the following environment variables:
- VIRTUAL_HOST: virtual host for which requests should be served by your container
  - e.g. metadata.ucsc-cgl.org for _redwood-metadata-server_
- LETSENCRYPT_HOST: domain for which SSL certificate should be generated (should match VIRTUAL_HOST)
  - e.g. metadata.ucsc-cgl.org for _redwood-metadata-server_
- VIRTUAL_PORT: port on your container where requests should be sent
  - e.g. 8444 for _redwood-metadata-server_
- HTTPS_METHOD: nohttp
  - Don't serve http requests. See the original project for details.
