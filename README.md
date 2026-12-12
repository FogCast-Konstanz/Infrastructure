# influx-cli

CLI for managing resources in InfluxDB v2

## Motivation

This repository decouples the `influx` CLI from the OSS `influxdb` codebase. Our goals are to:
1. Make it easier to keep the CLI up-to-date with InfluxDB Cloud API changes
2. Enable faster turn-around on fixes/features that only affect the CLI
3. Allow the CLI to be built & released for a wider range of platforms than the server can support

## Building the CLI

Follow these steps to build the CLI. If you're updating your CLI build, see *Updating openapi* below.
1. Clone this repo (influx-cli) and change to your _influx-cli_ directory.

   ```
   git clone git@github.com:influxdata/influx-cli.git
   cd influx-cli
   ```
   
2. Build the CLI. The `make` and `make influx` commands write the new binary to `bin/$(GOOS)/influx`.
   
   ```
   make
   ```
   
### Updating openapi

If you change or update your branch, you may also need to update `influx-cli/openapi` and regenerate the client code.
`influx-cli/openapi` is a Git submodule that contains the underlying API contracts and client used by the CLI.
We use [`OpenAPITools/openapi-generator`](https://github.com/OpenAPITools/openapi-generator) to generate
the HTTP client.

To update, run the following commands in your `influx-cli` repo:

1. Update the _openapi_ Git submodule. The following command pulls the latest commits for the branch and all submodules.

   `git pull --recurse-submodules`
   
2. With [Docker](https://docs.docker.com/get-docker/) running locally, regenerate _openapi_.

   `make openapi`
   
3. Rebuild the CLI

   `make`
 
## Running the CLI

After building, use `influx -h` to see the list of available commands.

### Enabling Completions

The CLI supports generating completions for `bash`, `zsh`, and `powershell`. To enable completions for a
single shell session, run one of these commands:
```
# For bash:
source <(influx completion bash)
# For zsh:
source <(influx completion zsh)
# For pwsh:
Invoke-Expression ((influx completion powershell) -join "`n`")
```
To enable completions across sessions, add the appropriate line to your shell's login profile (i.e. `~/.bash_profile`).

## Testing

Run `make test` to run unit tests.

## Logging und Datenschutz

Der Reverse-Proxy (`fogcast-reverse-proxy`) schreibt Zugriffe der gesamten FogCast-Seite ins Docker-Log.
IP-Adressen sind personenbezogene Daten (DSGVO), deshalb gilt:

- **IP-Adressen im Access-Log sind gekürzt:** Bei IPv4 wird das letzte Oktett auf `0` gesetzt
  (`141.37.12.85` → `141.37.12.0`), bei IPv6 bleiben nur die ersten zwei Gruppen (`2001:db8:85a3::1` → `2001:db8::`).
  Der Header `X-Forwarded-For` und `$remote_user` werden nicht protokolliert (`nginx.conf`).
- **Speicherdauer begrenzt:** Die Logs sind auf 3 Dateien × 10 MB begrenzt (`compose.yaml`, Treiber `json-file`)
  und werden fortlaufend überschrieben.
- **Error-Log:** Das Error-Log (Level `notice`) kann bei Fehlern, z. B. wenn das Rate-Limit greift,
  vollständige IP-Adressen enthalten. Es unterliegt derselben Größenbegrenzung.
- Die Weitergabe der echten IP an die Backends (`X-Real-IP`, `X-Forwarded-For`) und das Rate-Limit
  (`$binary_remote_addr`, nur im Arbeitsspeicher) sind davon nicht betroffen.

Logs ansehen:

```bash
docker logs fogcast-reverse-proxy
```

Die neuen Log-Optionen gelten erst, wenn der Container neu erstellt wird (`docker compose up -d`, z. B. durch das Ansible-Deployment).
