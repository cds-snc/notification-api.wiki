Lorsque vous configurez votre client API Notify pour le point de terminaison canadien, vous devez définir un paramètre URL de base avant votre clé API.

**Exemples :**

### Node JS
```
NotifyClient("https://api.notification.alpha.canada.ca", apiKey)
```
https://github.com/alphagov/notifications-node-client

### Java
```
public NotificationClient(final String apiKey, final String baseUrl) {
```
https://github.com/alphagov/notifications-java-client

### .Net
```
public NotificationClient(string baseUrl, string apiKey) 
```
https://github.com/alphagov/notifications-net-client

### Python
Voir les options de configuration : 
https://github.com/alphagov/notifications-python-client/blob/master/notifications_python_client/base.py#L22

### PHP
Voir les options de configuration : 
https://github.com/alphagov/notifications-php-client/blob/master/src/Client.php#L84