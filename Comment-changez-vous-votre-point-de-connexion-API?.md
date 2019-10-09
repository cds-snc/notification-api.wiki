Lorsque vous configurez votre client Notify api pour le système d'extrémité canadien, vous devez définir un paramètre d'URL de base avant votre clé api.

Exemples:

Node JS
NotifyClient("https://api.notification.alpha.canada.ca", apiKey)
https://github.com/alphagov/notifications-node-client

Java
public NotificationClient(final String apiKey, final String baseUrl) {
https://github.com/alphagov/notifications-java-client

.Net
public NotificationClient(string baseUrl, string apiKey) 
https://github.com/alphagov/notifications-net-client

Python
Voir les options de configuration: https://github.com/alphagov/notifications-python-client/blob/master/notifications_python_client/base.py#L22

PHP
Voir les options de configuration: https://github.com/alphagov/notifications-php-client/blob/master/src/Client.php#L84