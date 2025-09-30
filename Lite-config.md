We can configure instances with URL parameters:

```
?lite_config=CAS&filename=<filename>&iv=<iv>
```

To configure the deployment, we need to set the `LITE_CONFIG` variable. e.g., 

```
LITE_CONFIG='{"CAS": {"URL": "https://path/","KEY": "some-key"}}'
```

Within Lite, this is attached to the session as `session$userData$LITE_VERSION` and `session$userData$LITE_CONFIG` (where `LITE_VERSION` is the value of `lite_config` in the URL parameter.

Use this conditionally throughout the app, as needed.. e.g., https://github.com/iNZightVIT/Lite/blob/dev/panels/A1_About/2_about-panel-server.R#L53