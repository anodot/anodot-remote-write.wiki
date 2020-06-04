   * [General concept](#general-concept)
   * [Limitations](#limitations)
      * [Escape chars](#escape-chars)
      * [Max property length](#max-property-length)
      * [Number of properties](#number-of-properties)

# General concept
A Prometheus metric is composed of several fields:

* Metric name
* Any number of labels (can be 0), represented as a key-value array
* Current metric value
* Optional metric timestamp

Prometheus label example:

```shell script
http_requests_total{method="post",code="200"} 1027 1395066363000
```

The preceding Prometheus metric will be converted to an Anodot 2.0 metric :
```json
{
  "properties": {
    "code": "200",
    "method": "post",
    "what": "http_requests_total"
  },
  "timestamp": 1395066363,
  "value": 1027,
  "tags": {}
}
```

# Limitations
## Escape chars

“.” (dot), “=” (equal sign), and space characters are not permitted in property names and values. They will be replaced with the “_” (underscore) character.

## Max property length

* property name will be trimmed to 50 chars.
* property value will be trimmed to 150 chars.

## Number of properties

Between 1 and 20 properties per metric are permitted. If a metric has more than 20 properties, it will be dropped, and not sent to Anodot.
This can be fixed by applying [write_relabel_configs](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#relabel_config), with a `labeldrop` configuration.

# Next

See [this](https://github.com/anodot/anodot-remote-write/wiki/Advanced-features#adding-dynamic-tags-to-anodot-metrics) article on how to set Anodot metrics tags from Prometheus labels