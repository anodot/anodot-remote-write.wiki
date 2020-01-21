This sections described how to add dynamic tags to Anodot metrics.

Static tags could be added by using `ANODOT_TAGS` environment variable. Such tags are applied to all metrics which are processed by anodot-remote-write.

Prometheus labels which are has prefix `anodot_tag_` will be automatically converted to Anodot Metric Tags and not included as dimension. 
More information on how does transformation form Prometheus to Anodot metrics could be found here(TODO link)

Assuming, we are using next relabel configuration:

```yaml
    metric_relabel_configs:
      - source_labels: [job]
        regex:         (.*)
        target_label:  anodot_tag_job_name
        replacement:   tag-${1}
```

Tag `job_name=tag-${job}` will be added to all metrics before sending to Anodot.

Some more examples on how Prometheus labels could be converted to Anodot Metric tags
 - **anodot_tag_**job_name `->` ~~anodot_tag_~~job_name
 - **anodot_tag_**instance_name `->` ~~anodot_tag_~~instance_name