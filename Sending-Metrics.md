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