When setting up your Notify api client for the Canadian endpoint you need to pass a base url parameter before your api key.

```
NotifyClient(baseUrl, apiKey)
```

**Example:**
```
NotifyClient("https://api.notification.alpha.canada.ca", apiKey)
```


