# Sending metrics

The js-doc for sending metrics:
 
```javascript

    /**
     * Send anonymized metrics to the usage reporting system. The metrics event name
     * will be prepended with the app-id of the calling Graph App.
     *
     * @param category a general category for the event
     * @param label the specific event
     * @param properties values which detail the event
     */
    public async sendMetrics(category: string, label: string, properties: MetricsProperties) {}
```

Where `MetricsProperties` looks like:
```
interface MetricsProperties {
    [key: string]: string | number | Date | boolean;
}
```

Which can be used from the Development App's javascript console as:
```
neo4jDesktopApi.sendMetrics("demo","something", {k:'v'})

```

That call will post an event named `DESKTOP_DEVELOPMENT_APP-demo-something`. The `DESKTOP_DEVELOPMENT_APP` is automatically prepended to the category and label.