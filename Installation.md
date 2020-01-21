# Installing application

Optional Configuration options. Should be specified under `configuration.env` section in values.yaml

| Env variable                | Description                                                                   | Default       | 
| ----------------------------|-------------------------------------------------------------------------------| --------------|
| ANODOT_LOG_LEVEL            | Application log level. Supported options are: `1, 2, 3, 4, 5`| 3          |
| ANODOT_TAGS                 | Format `TAG1=VALUE1;TAG2=VALUE2` Static tags that will be added to Anodot |["source":"prometheus-remote-write"]|
| ANODOT_HTTP_DEBUG_ENABLED   | Should be used to enable HTTP requests/response dumps to stdout |false|
| K8S_RELABEL_SERVICE_URL     | URL to retrieve pods relabel information. More details in `Feature: Rewriting pod name` section.  |""|

`ANODOT_LOG_LEVEL` may accept next values:

0 - Generally useful for this to ALWAYS be visible to an operator
1 - A reasonable default log level if you don't want verbosity.
2 - Useful steady state information about the service and important log messages that may correlate to significant changes in the system. This is the recommended default log level.
3 - Extended information about changes
4 - Debug level verbosity
5 - Trace level verbosity


## Prerequisites
- Docker 1.18ce.
- Prometheus Server

### Using helm

```shell script
helm repo add anodot https://anodot.github.io/helm-charts
```

```shell script
helm fetch anodot/anodot-prometheus-remote-write --untar
```

Navigate to `anodot-prometheus-remote-write` folder and edit `values.yaml`with required values (image version, anodot token,
etc)

Run next command to install chart
```shell script
helm upgrade -i anodot-remote-write . --namespace=monitoring
```

This command will install application in `monitoring` namespace.

### Using docker-compose

```shell script
cd deployment/docker-compose
```
Open `docker-compose.yaml` and edit if needed, specifying required configuration parameters.
Run next command to start application:
```shell script
docker-compose up -d 
``` 