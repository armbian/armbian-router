<h2 align="center">
  <a href=#><img src="https://raw.githubusercontent.com/armbian/.github/master/profile/logosmall.png" alt="Armbian logo"></a>
  <br><br>
</h2>

# Armbian Router (dlrouter)

## Purpose of This Repository

This repository contains the source code for the **Armbian redirector service** (`dlrouter`), an HTTP service that intelligently redirects users to the best available mirror for Armbian OS image downloads and APT package archives. It uses GeoIP, distance, weighting, and health checks to pick an optimal mirror from a pool of candidates.

## Features

- GeoIP + distance-based routing (MaxMind MMDB)
- Server weighting and pooling (top N servers are selected, not a single one)
- Health checks for HTTP and TLS endpoints
- Rule-based mirror filtering (e.g. by ASN or country ISO code)
- Path-based download mapping (symlink-like rewrites via a CSV map)
- Prometheus `/metrics` endpoint
- Dynamic SVG status badges for mirror lists

## Built With

- **Go 1.21** (module `github.com/armbian/redirector`)
- [`go-chi/chi`](https://github.com/go-chi/chi) HTTP router with the `chi-middleware/logrus-logger` middleware
- [`spf13/viper`](https://github.com/spf13/viper) for YAML configuration
- [`oschwald/maxminddb-golang`](https://github.com/oschwald/maxminddb-golang) for GeoIP lookups
- [`gwatts/rootcerts`](https://github.com/gwatts/rootcerts) for the Mozilla CA bundle used by the TLS check
- [`hashicorp/golang-lru`](https://github.com/hashicorp/golang-lru) for the result cache
- [`prometheus/client_golang`](https://github.com/prometheus/client_golang) for metrics
- [`sirupsen/logrus`](https://github.com/sirupsen/logrus) for logging
- **Ginkgo v2** + **Gomega** for tests
- Container image based on `gcr.io/distroless/static:nonroot`

## Repository Layout

```
.
├── cmd/
│   ├── main.go              # Service entry point
│   └── db/genaccessors.go   # Code generator for db/accessors.go
├── db/
│   ├── accessors.go         # Generated field accessors used by rule matching
│   └── structs.go
├── middleware/
│   └── middleware.go
├── util/
│   ├── certificates.go      # Mozilla CA bundle handling for TLS checks
│   └── util.go
├── assets/                  # status-up / status-down / status-unknown SVG badges
├── check.go / check_test.go # HTTP and TLS health checks
├── map.go / map_test.go     # dl_map path rewriting
├── mirrors.go               # Mirror list & selection
├── redirector.go            # Redirect logic
├── servers.go               # Server pool management
├── http.go                  # HTTP routes & handlers
├── config.go                # Configuration loading (Viper / YAML)
├── armbianmirror_suite_test.go
├── dlrouter.yaml            # Example configuration
├── Dockerfile
└── .drone.yml
```

## Building

### From source

Requires Go 1.21 or newer.

```sh
go build -o dlrouter ./cmd/main.go
```

### Docker

A multi-stage `Dockerfile` is provided; the final image is a distroless `nonroot` container with the `dlrouter` binary at `/bin/dlrouter`.

```sh
docker build -t armbian-router .
docker run --rm -v "$PWD/dlrouter.yaml:/dlrouter.yaml" armbian-router
```

Pre-built images are published to GHCR at `ghcr.io/armbian/armbian-router:latest`.

## Running Tests

Tests use Ginkgo v2:

```sh
go install github.com/onsi/ginkgo/v2/ginkgo
ginkgo --randomize-all --p --cover --coverprofile=cover.out .
go tool cover -func=cover.out
```

## Configuration

Configuration is loaded from a YAML file (see `dlrouter.yaml` for an example). The service supports two operation modes:

- **Redirect** – standard mirror redirect based on GeoIP, weighting, and health.
- **Download Mapping** – when `dl_map` is set, paths are rewritten according to a CSV map (think symlinks in a generated file).

### Example

```yaml
# GeoIP Database Path
geodb: GeoLite2-City.mmdb

# Comment out to disable
dl_map: userdata.csv

# LRU Cache Size (in items)
cacheSize: 1024

# Server definition
# Weights behave like nginx: weights > 1 raise selection probability.
# By default, the top 3 servers are considered when choosing the best.
# server = full url or host+path
# weight = int
# optional: latitude, longitude (float)
# optional: protocols (list/array)
servers:
  - server: armbian.12z.eu/apt/
  - server: armbian.chi.auroradev.org/apt/
    weight: 15
    latitude: 41.8879
    longitude: -88.1995
  # Server advertising additional protocols (e.g. rsync source)
  - server: mirrors.dotsrc.org/armbian-apt/
    weight: 15
    protocols:
      - http
      - https
      - rsync
  # Server with routing rules
  - server: armbian.lv.auroradev.org/apt/
    rules:
      # Exclude Google's ASN
      - field: asn.autonomous_system_number
        is_not: 15169
      # Disallow Russian ISPs
      - field: location.country.iso_code
        not_in:
          - RU
```

Supported rule matchers: `is`, `is_not`, `in`, `not_in`. Rule `field` references the `db` package accessors generated from the GeoIP record struct.

## Health Checks

### HTTP

Verifies server accessibility over HTTP. If the server returns a forced redirect to an `https://` URL, it is treated as HTTPS-only. If the HTTPS endpoint redirects down to HTTP, the server is marked down (requests must never downgrade).

### TLS

Verifies the certificate chain against the Mozilla CA bundle, which is loaded on startup and on reload. The Mozilla bundle is fetched from GitHub each time (its HG mirror is slow); this avoids host-OS trust store quirks around date validation.

## HTTP API

| Path                     | Description |
| ------------------------ | ----------- |
| `/status`                | Simple health check (for use behind nginx etc.) |
| `/reload`                | Flushes cache and reloads configuration/mapping. Requires `reloadToken` set in config and a matching `Authorization: Bearer TOKEN` header. |
| `/mirrors`               | All mirrors in the legacy (by region) format |
| `/mirrors.json`          | All mirrors in the JSON format (see example below) |
| `/mirrors/{server}.svg`  | Dynamic status badge SVG for a given server |
| `/dl_map`                | JSON-encoded download mappings |
| `/geoip`                 | GeoIP information for the requester |
| `/region/{REGION}/{PATH}`| Force a redirect to a specific region (`NA`, `EU`, `AS`) |
| `/metrics`               | Prometheus metrics (publicly exposed) |

Example `/mirrors.json` entry:

```json
[
  {
    "available": true,
    "host": "imola.armbian.com",
    "path": "/apt/",
    "latitude": 46.0503,
    "longitude": 14.5046,
    "weight": 10,
    "continent": "EU",
    "lastChange": "2022-08-12T06:52:35.029565986Z"
  }
]
```

## Continuous Integration

For an overview of this repository's CI pipelines and their current status, see the Armbian CI dashboard:

👉 <https://actions.armbian.com/?repo=armbian-router>

## Contributing

Contributions are welcome. The codebase is actively being cleaned up and standardized; adding tests is especially appreciated — see `check_test.go` and `map_test.go` for examples.

## License

Licensed under the ISC-style license — see [LICENSE](LICENSE). © 2022 Tyler Stuyfzand and the Armbian Project.

## Related

- Armbian website: <https://www.armbian.com>
- Armbian documentation: <https://docs.armbian.com>
