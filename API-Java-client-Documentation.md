Cette documentation s'adresse aux développeurs intéressés par l'utilisation de la API Java client de notification CDS-SNC pour l'envoi d'e-mails ou de messages texte.

Le système de notification CDS-SNC est basé sur le travail effectué par GOV.UK de [Notification](https://www.notifications.service.gov.uk/). 

#### Remarque importante
> Pour vous connecter au système de notification CDS-SNC, vous devez utiliser un client GOV.UK. Cela signifie que certains messages d'erreur que vous obtenez sont spécifiques à GOV.UK Notification et vous lient directement à leur instance. Nous en sommes conscients et nous prévoyons de changer cela à l'avenir avec le développement de nos propres clients.

Nous vous recommandons d'utiliser cette bibliothèque client plutôt que [l'API](https://github.com/cds-snc/notification-api) directement, car il n'y a pas de documentation pour utiliser l'API de cette façon

# Configurer le client

## Installer le client

'notifications-java-client` se déploie à Bintray.

Aller à la page [GOV.UK Notification Java page client sur Bintray](https://bintray.com/gov-uk-Notification/maven/notifications-java-client) [lien externe]:

1. Sélectionnez __Set me up!__ et utilisez les instructions de téléchargement appropriées.
1. Allez dans la section Paramètres de construction Maven de la page et copiez l'extrait de code de dépendance approprié.

Consulter le [client journal des modifications](https://github.com/alphagov/notifications-java-client/blob/master/CHANGELOG.md) pour le numéro de version et les dernières mises à jour.

## Créer une nouvelle instance du client

Ajoutez ce code à votre application :

```java
import uk.gov.service.Notification.NotificationClient;
NotificationClient client = new NotificationClient(apiKey, apiEndpoint);
```
**Remarque: Laisser un `/`à la fin de votre apiEndpoint causera une erreur `template missing required fields`**

Pour obtenir une clé API,[identifiez-vous](https://notification.cdssandbox.xyz/) et allez à la page __API integration__. Vous trouverez plus d'informations dans la section[clé API](#api-keys) de la documentation.

**Remarque: Changez votre endpoint a api.notification.alpha.canada.ca**

# Envoyer un message

Vous pouvez utiliser le système pour envoyer des messages texte ou des e-mails.

## envoyer un message SMS

### Méthode

```java
SendSmsResponse response = client.sendSms(
    templateId,
    phoneNumber,
    personalisation,
    reference,
    smsSenderId
);
```

### Modificateurs

#### templateId (nécessaire)

[s'identifier](https://www.notifications.service.gov.uk/) and go to the __Templates__ page pour rechercher l'ID de modèle..

```
String templateId="f33517ff-2a88-4f6e-b855-c550268ce08a";
```

#### phoneNumber (nécessaire)

Le numéro de téléphone du destinataire du SMS. Ce numéro peut être un numéro canadien ou international

```
String phoneNumber="555-555-5555";
```

#### personalisation (nécessaire)

Si un modèle comporte des champs réservés à des informations personnalisées telles que le nom ou le numéro de référence, vous devez fournir leurs valeurs dans une carte. Par exemple :

```java
Map<String, Object> personalisation = new HashMap<>();
personalisation.put("first_name", "Amala");
personalisation.put("application_date", "2019-01-01");
personalisation.put("list", listOfItems); // Will appear as a comma separated list in the message
```

Si un modèle n'a pas de champs de remplacement pour les informations personnalisées, vous devez passer dans une carte vide ou 'null'.

#### reference (nécessaire)

Un identifiant unique que vous créez. Cette référence identifie un seul avis unique ou un lot d'avis. Il ne doit pas contenir d'informations personnelles telles que le nom ou l'adresse postale. Si vous n'avez pas de référence, vous devez passer dans une chaîne vide ou `null`. 

```
String reference='STRING';
```

#### smsSenderId (optionnelles)

Un identificateur exclusif de l'expéditeur de la notification par SMS. Pour trouver cette information, allez à l'écran __Text Message sender__ settings :

1. Connectez-vous à votre compte.
1. aller à __Paramètres__.
1. Si vous devez changer de service, sélectionnez __Changer de service__ dans le coin supérieur droit de l'écran et sélectionnez le bon.
1. aller à les __
Paramètres du message texte__ et sélectionnez __Modifier__ sur la ligne __Envoyer des messages textes__.

Dans cet écran, vous pouvez ensuite effectuer les opérations suivantes:

  - copier sender ID que vous voulez utiliser et le coller dans la méthode
  - sélectionnez __Change__ pour changer l'expéditeur par défaut que le service utilisera, et sélectionnez __Save__.

```
String smsSenderId='8e222534-7f05-4972-86e3-17c5d9f894e2'
```


Si vous n'avez pas un `smsSenderId', vous pouvez omettre cet modificateur.

### Réponse

Si la demande au client est réussie, le client renvoie une `SendSmsResponse`.:

```java
UUID notificationId;
Optional<String> reference;
UUID templateId;
int templateVersion;
String templateUri;
String body;
Optional<String> fromNumber;
```

Si vous utilisez la touche[test clé API](#test), tous vos messages reviennent avec un statut `delivered'.

Tous les messages envoyés à l'aide des touches[team and whitelist](#team-and-whitelist) ou[live](#live) apparaissent sur votre tableau de bord.

### Codes d'erreur

Si la demande n'aboutit pas, le client renvoie un `NotificationClientException` contenant le code d'erreur correspondant:

|httpResult|Message|réparer|
|:---|:---|:---|
|`400`|`[{`<br>`"error": "BadRequestError",`<br>`"message": "Can't send to this recipient using a team-only API key"`<br>`]}`|Utilisez le bon type de clé API|
|`400`|`[{`<br>`"error": "BadRequestError",`<br>`"message": "Can't send to this recipient when service is in trial mode"`<br>`}]`|Votre service ne peut pas envoyer cette notification en mode d'essai.|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Error: Your system clock must be accurate to within 30 seconds"`<br>`}]`|Vérifier l'horloge de votre système|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Invalid token: signature, api token not found"`<br>`}]`|Utilisez le bon type de clé API|
|`429`|`[{`<br>`"error": "RateLimitError",`<br>`"message": "Exceeded rate limit for key type TEAM/TEST/LIVE of 3000 requests per 60 seconds"`<br>`}]`|Dépassement de la limite de débit API|
|`429`|`[{`<br>`"error": "TooManyRequestsError",`<br>`"message": "Exceeded send limits (LIMIT NUMBER) for today"`<br>`}]`|Refer to [service limits](#service-limits) for the limit number|
|`500`|`[{`<br>`"error": "Exception",`<br>`"message": "Internal server error"`<br>`}]`|limite d'envoi dépassée|

## Envoyer un email

### Méthode

```java
SendEmailResponse response = client.sendEmail(
    templateId,
    emailAddress,
    personalisation,
    reference,
    emailReplyToId
);
```

### Modificateurs


#### templateId (nécessaire)

[s'identifier](https://notification.cdssandbox.xyz/) and go to the Templates page pour rechercher l'ID de modèle

```
String templateId="f33517ff-2a88-4f6e-b855-c550268ce08a";
```

#### emailAddress (nécessaire)

L'adresse courriel du destinataire

```
String emailAddress='sender@something.com';
```

#### personnalisation (nécessaire)

Si un modèle comporte des champs réservés à des informations personnalisées telles que le nom ou la date d'application, vous devez fournir leurs valeurs dans une carte. Par exemple:

```java
Map<String, Object> personalisation = new HashMap<>();
personalisation.put("first_name", "Amala");
personalisation.put("application_date", "2018-01-01");
personalisation.put("list", listOfItems); // Will appear as a bulleted list in the message

```
Si un modèle n'a pas de champs de remplacement pour les informations personnalisées, vous devez passer dans une carte vide ou 'null'.

#### reference (nécessaire)

Un identifiant unique que vous créez. Cette référence identifie un seul avis unique ou un lot d'avis. Il ne doit pas contenir d'informations personnelles telles que le nom ou l'adresse postale. Si vous n'avez pas de référence, vous devez passer dans une chaîne vide ou 'null'.

```
String reference='STRING';
```

#### emailReplyToId (optionnelles)

Il s'agit d'une réponse par courriel à l'adresse que vous avez indiquée pour recevoir les réponses de vos utilisateurs. Votre service ne peut pas être mis en service tant que vous n'avez pas configuré au moins une de ces adresses courriels. A mettre en place \:

1. Connectez-vous à votre compte.
1. aller à Paramètres.
1. Si vous devez changer de service, sélectionnez **Changer de service** dans le coin supérieur droit de l'écran et sélectionnez le bon.
1. aller à __Paramètres du courriel__ et sélectionnez Modifier sur la ligne __Adresses courriel de réponse__.
1. sélectionnez __Configurer__ pour spécifier l'adresse e-mail de réception des réponses, puis sélectionnez __Save__.

```
String emailReplyToId='8e222534-7f05-4972-86e3-17c5d9f894e2'
```

Si vous n'avez pas de `emailReplyToId', vous pouvez omettre cet modificateur.

### Réponse

Si la demande au client est réussie, le client renvoie une  `SendEmailResponse`:

```java
UUID notificationId;
Optional<String> reference;
UUID templateId;
int templateVersion;
String templateUri;
String body;
String subject;
Optional<String> fromEmail;
```

### Codes d'erreur

Si la demande n'aboutit pas, le client renvoie un 'NotificationClientException' contenant le code d'erreur correspondant:

|httpResult|Message|réparer|
|:--- |:---|:---|
|`400`|`[{`<br>`"error": "BadRequestError",`<br>`"message": "Can't send to this recipient using a team-only API key"`<br>`]}`|Utiliser le bon type de clé API|
|`400`|`[{`<br>`"error": "BadRequestError",`<br>`"message": "Can't send to this recipient when service is in trial mode - see https://www.notifications.service.gov.uk/trial-mode"`<br>`}]`|Votre service ne peut pas envoyer cette notification en mode d'essai.|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Error: Your system clock must be accurate to within 30 seconds"`<br>`}]`|Vérifier l'horloge de votre système|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Invalid token: signature, api token not found"`<br>`}]`|Utilisez la bonne clé API.|
|`429`|`[{`<br>`"error": "RateLimitError",`<br>`"message": "Exceeded rate limit for key type TEAM/TEST/LIVE of 3000 requests per 60 seconds"`<br>`}]`|Vous avez dépassé votre limite de débit API|
|`429`|`[{`<br>`"error": "TooManyRequestsError",`<br>`"message": "Exceeded send limits (LIMIT NUMBER) for today"`<br>`}]`|Vous avez dépassé votre limite de débit API|
|`500`|`[{`<br>`"error": "Exception",`<br>`"message": "Internal server error"`<br>`}]`|Notification n'a pas été en mesure de traiter la demande, envoyez à nouveau votre notification.|

## Envoyer un fichier par email

Envoyez des fichiers sans avoir besoin de pièces jointes.

Il s'agit d'une fonction sur invitation seulement. [Contactez-nous](https://notification.alpha.canada.ca/support/ask-question-give-feedback) pour l'activer.

Pour envoyer un fichier par courriel, ajoutez un champ de remplacement au modèle, puis téléchargez un fichier. Le champ de l'espace réservé contiendra un lien sécurisé pour télécharger le fichier.

#### Ajouter un champ de caractère de remplissage au modèle

1. Connectez-vous à votre compte.
1. aller à __Modèles__ et sélectionnez le modèle de courriel approprié.
1. Ajoutez un champ de caractère de remplissage au modèle de courriel à l'aide de crochets doubles. Par exemple :

"trouvez votre dossier ici: ((link_to_document))"

#### Téléchargez votre fichier

Le fichier que vous téléchargez doit être un fichier PDF plus petit que 2MB.

1. Convertir le PDF en un fichier `byte[]`.
1. Passez `byte[]` à l'argument de personnalisation.
1. Appelez le [sendEmail method](#send-an-email).

Par exemple:

```java
ClassLoader classLoader = getClass().getClassLoader();
File file = new File(classLoader.getResource("document_to_upload.pdf").getFile());
byte [] fileContents = FileUtils.readFileToByteArray(file);

HashMap<String, Object> personalisation = new HashMap();
personalisation.put("link_to_document", client.prepareUpload(fileContents));
client.sendEmail(templateId,
                 emailAddress,
                 personalisation,
                 reference,
                 emailReplyToId);
```

### Codes d'erreur

Si la requête n'aboutit pas, le client renvoie un `HTTPError` contenant le code d'erreur correspondant.

|error.status_code|error.message|réparer|
|:---|:---|:---|
|`400`|`[{`<br>`"error": "BadRequestError",`<br>`"message": "Can't send to this recipient using a team-only API key"`<br>`]}`|Utilisez la bonne clé API)|
|`400`|`[{`<br>`"error": "BadRequestError",`<br>`"message": "Can't send to this recipient when service is in trial mode - see https://www.notifications.service.gov.uk/trial-mode"`<br>`}]`|Impossible de l'envoyer à ce destinataire lorsque le service est en mode d'essai|
|`400`|`[{`<br>`"error": "BadRequestError",`<br>`"message": "Unsupported document type '{}'. Supported types are: {}"`<br>`}]`|Le document que vous téléchargez doit être un fichier PDF|
|`400`|`[{`<br>`"error": "BadRequestError",`<br>`"message": "Document didn't pass the virus scan"`<br>`}]`|Le document que vous téléchargez doit être exempt de virus.|
|`400`|`[{`<br>`"error": "BadRequestError",`<br>`"message": "Service is not allowed to send documents"`<br>`}]`|Contactez l'équipe SNC Notification|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Error: Your system clock must be accurate to within 30 seconds"`<br>`}]`|vérifier l'horloge de votre système|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Invalid token: signature, api token not found"`<br>`}]`|Utilisez la bonne clé API|
|`429`|`[{`<br>`"error": "RateLimitError",`<br>`"message": "Exceeded rate limit for key type TEAM/TEST/LIVE of 3000 requests per 60 seconds"`<br>`}]`|Dépassement de la limite de débit de l'API|
|`429`|`[{`<br>`"error": "TooManyRequestsError",`<br>`"message": "Exceeded send limits (LIMIT NUMBER) for today"`<br>`}]`|Dépassement de la limite d'envoi|
|`500`|`[{`<br>`"error": "Exception",`<br>`"message": "Internal server error"`<br>`}]`|Notification n'a pas été en mesure de traiter la demande, envoyez à nouveau votre notification.|
|`N\A`|`Document is larger than 2MB`|`Le document est plus grand que 2MB`|


## Statut - texte et courriel

|Statut|Renseignements|
|:---|:---|
|Created|Notification a placé le message dans une file d'attente, prêt à être envoyé au fournisseur. Il ne devrait rester dans cet état que quelques secondes.|
|Sending|Notification a envoyé le message au fournisseur. Le fournisseur tentera de transmettre le message au destinataire. Notification attend les informations de livraison.|
|Delivered|Le message a été transmis avec succès.|
|Failed|Ceci couvre tous les états de défaillance:<br>- `permanent-failure` - "Le fournisseur n'a pas pu livrer le message parce que l'adresse électronique ou le numéro de téléphone était erroné. Vous devez supprimer ces adresses e-mail ou numéros de téléphone de votre base de données. Vous serez toujours facturé pour les messages texte à des numéros qui n'existent pas."<br>- `temporary-failure` - "Le fournisseur n'a pas pu livrer le message après avoir essayé pendant 72 heures. Cela peut se produire lorsque la boîte de réception du destinataire est pleine ou lorsque son téléphone est éteint. Vous pouvez réessayer d'envoyer le message. Vous devrez quand même payer des frais pour l'envoi de messages texte à des téléphones qui n'acceptent pas les messages."<br>- `technical-failure` - "Votre message n'a pas été envoyé parce qu'il y avait un problème entre Notification et le fournisseur. <br>Vous devrez réessayer d'envoyer vos messages. Vous ne serez pas facturé pour les messages texte qui sont affectés par une panne technique."|

## Statut - texte seulement

|Statut|Renseignements|
|:---|:---|
|Pending|GOV.UK Notification is waiting for more delivery information.<br>GOV.UK Notification received a callback from the provider but the recipient's device has not yet responded. Another callback from the provider determines the final status of the notification.|
|Sent / Sent internationally|Le message a été envoyé à un numéro international. Dans certains pays, les réseaux mobiles ne fournissent plus d'informations de livraison. L'API Notification client renvoie cet état sous la forme " envoyé ". L'application Notification client renvoie ce statut comme `Envoyé à l'international`.|

## Obtenir le statut d'un message

### Méthode

```java
Notification notification = client.getNotificationById(notificationId);
```

### Modificateurs

#### notificationId (nécessaire)

ID de l'avis. Vous pouvez trouver l'ID de notification dans la réponse à l'appel de la méthode de notification originale).

Vous pouvez aussi le trouver dans votre Tableau de bord.

1. Connectez-vous à votre compte. Sélectionnez __Tableau de bord__.
1. sélectionnez __courriels envoyé__ ou __messages textes envoyé__
1. Sélectionnez l'avis approprié.
1. Copiez l'ID de notification à partir de l'URL de fin de page, par exemple  `https://notification.alpha.canada.ca/services/af90d4cb-ae88-4a7c-a197-5c30c7db423b/notification/ID`.

### Response

Si la demande est acceptée, le client retourne un `Notification`:

```java
UUID id;
Optional<String> reference;
Optional<String> emailAddress;
Optional<String> phoneNumber;
Optional<String> line1;
Optional<String> line2;
Optional<String> line3;
Optional<String> line4;
Optional<String> line5;
Optional<String> line6;
Optional<String> postcode;
Optional<String> postage;
String notificationType;
String status;
UUID templateId;
int templateVersion;
String templateUri;
String body;
Optional<String subject;
DateTime createdAt;
Optional<DateTime> sentAt;
Optional<DateTime> completedAt;
Optional<DateTime> estimatedDelivery;
Optional<String> createdByName;
```

### codes d'erreur

Si la demande n'aboutit pas, le client renvoie un `NotificationClientException` contenant le code d'erreur correspondant.:

|httpResult|Message|réparer|
|:---|:---|:---|
|`400`|`[{`<br>`"error": "ValidationError",`<br>`"message": "id is not a valid UUID"`<br>`}]`|vérifiez la ID de la notification|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Error: Your system clock must be accurate to within 30 seconds"`<br>`}]`|Vérifier l'horloge de votre système|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Invalid token: signature, api token not found"`<br>`}]`|Utiliser la bonne clé API.|
|`404`|`[{`<br>`"error": "NoResultFound",`<br>`"message": "No result found"`<br>`}]`|vérifiez la ID de la notification|


## Obtenir l'état de plusieurs messages

Cet appel API renvoie une page de 250 messages et statuts au maximum. Vous pouvez obtenir soit les messages les plus récents, soit des messages plus anciens en spécifiant un ID de notification particulier dans le modificateur olderThanId.

Vous ne pouvez obtenir l'état des messages que s'ils datent de sept jours ou plus récents.

### méthode

```java
NotificationList notification = client.getNotifications(
    status,
    notificationType,
    reference,
    olderThanId
);
```

Pour obtenir les messages les plus récents, vous devez passer un argument `olderThanId' ou `null' vide.

Pour obtenir des messages plus anciens, passez l'ID d'une notification plus ancienne dans l'argument `olderThanId'. Ceci renvoie les messages les plus anciens suivants de l'ID d'avis spécifié.

### modificateur

Vous pouvez passer en arguments vides ou `null' pour ignorer ces filtres

#### statut (optionnelles)

| status | descriptif | textes | courriel |
|:--- |:--- |:--- |:--- |
|created|Notification a placé le message dans une file d'attente, prêt à être envoyé au fournisseur. Il ne devrait rester dans cet état que quelques secondes.|Yes|Yes|
|sending|Notification a envoyé le message au fournisseur. Le fournisseur tentera de transmettre le message au destinataire. Notification attend les informations de livraison.|Yes|Yes|
|delivered|Le message a été transmis avec succès|Yes|Yes|
|sent / sent internationally|Le message a été envoyé à un numéro international. Dans certains pays, les réseaux mobiles ne fournissent plus d'informations de livraison.|Yes||
|pending|Notification attend plus d'informations de livraison. <br> Notification a reçu un rappel du fournisseur mais l'appareil du destinataire n'a pas encore répondu. Un autre rappel du fournisseur détermine le statut final de l'avis.|Yes||
|failed|Retourne tous les états de défaillance:<br>- défaillance permanente<br>- défaillance temporaire<br>- Défaillance technique|Yes|Yes|
|défaillance permanente|Le fournisseur n'a pas pu livrer le message parce que l'adresse électronique ou le numéro de téléphone était erroné. Vous devez supprimer ces adresses e-mail ou numéros de téléphone de votre base de données. Vous serez toujours facturé pour les messages texte à des numéros qui n'existent pas.|Yes|Yes|
|défaillance temporaire|Le fournisseur n'a pas pu livrer le message après avoir essayé pendant 72 heures. Cela peut se produire lorsque la boîte de réception du destinataire est pleine ou lorsque son téléphone est éteint. Vous pouvez réessayer d'envoyer le message. Vous devrez quand même payer des frais pour l'envoi de messages texte à des téléphones qui n'acceptent pas les messages.|Yes|Yes|
|Défaillance technique|"Votre message n'a pas été envoyé parce qu'il y avait un problème entre Notification et le fournisseur. 
Vous devrez réessayer d'envoyer vos messages. Vous ne serez pas facturé pour les messages texte qui sont affectés par une panne technique."|Yes|Yes|

#### notificationType (optionnelles)

You can filter by:

* `email`
* `sms`

#### reference (optionnelles)

Un identifiant unique que vous créez si nécessaire. Cette référence identifie un seul avis unique ou un lot d'avis. Il ne doit pas contenir d'informations personnelles telles que le nom ou l'adresse postale.

```
String reference='STRING';
```

#### olderThanId (optionnelles)

Entrez l'ID d'une notification dans cet argument. Si vous utilisez cet argument, le client renvoie les 250 notifications reçues suivantes plus anciennes que l'ID donné.

```
String olderThanId='8e222534-7f05-4972-86e3-17c5d9f894e2'
```

Si vous passez un argument vide ou "null", le client retourne les 250 notifications les plus récentes.

### Response

Si la demande au client est acceptée, le client retourne une. `NotificationList`:

```java
List<Notification> notifications;
String currentPageLink;
Optional<String> nextPageLink;
```

### Error codes

Si la demande n'aboutit pas, le client renvoie un `NotificationClientException` contenant le code d'erreur correspondant:

|httpResult|Message||
|:---|:---|:---|
|`400`|`[{`<br>`"error": "ValidationError",`<br>`"message": "bad status is not one of [created, sending, sent, delivered, pending, failed, technical-failure, temporary-failure, permanent-failure, accepted, received]"`<br>`}]`|Contacter l'équipe SNC Notification|
|`400`|`[{`<br>`"error": "ValidationError",`<br>`"message": "Applet is not one of [sms, email, letter]"`<br>`}]`|Contacter l'équipe SNC Notification|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Error: Your system clock must be accurate to within 30 seconds"`<br>`}]`|vérifier l'horloge de votre système|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Invalid token: signature, api token not found"`<br>`}]`|Utilisez la bonne clé API.|


# Obtenir un modèle

## Obtenir un modèle par ID

### Méthode

Cela renvoie la dernière version du modèle.

```java
Template template = client.getTemplateById(templateId);
```

### Modificateurs

#### templateId (nécessaire)

Connectez-vous à votre compte et allez à la page __Modèles__ pour trouver l'ID du modèle.

```
String templateId='f33517ff-2a88-4f6e-b855-c550268ce08a';
```

### Réponse

Si la demande est acceptée, le client retourne un 'modèle': 

```java
UUID id;
String name;
String templateType;
DateTime createdAt;
Optional<DateTime> updatedAt;
String createdBy;
int version;
String body;
Optional<String> subject;
Optional<Map<String, Object>> personalisation;
```

### Error codes

Si la demande n'aboutit pas, le client renvoie un `NotificationClientException` contenant le code d'erreur correspondant:

|httpResult|Message|réparer|
|:---|:---|:---|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Error: Your system clock must be accurate to within 30 seconds"`<br>`}]`|Vérifier l'horloge de votre système|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Invalid token: signature, api token not found"`<br>`}]`|Utiliser la bonne clé API.|
|`404`|`[{`<br>`"error": "NoResultFound",`<br>`"message": "No Result Found"`<br>`}]`|Cvérifiez l'ID de votre modèle|


## Obtenir un modèle par ID et version

### Méthode

```java
Template template = client.getTemplateVersion(templateId, version);
```

### modificateurs

#### templateId (nécessaire)

Connectez-vous à votre compte et allez à la page __Modèles__ pour trouver l'ID du modèle.

```
String templateId='f33517ff-2a88-4f6e-b855-c550268ce08a';
```

#### variante (nécessaire)

Le numéro de version du modèle.

### Réponse

Si la demande est acceptée, le client retourne un " modèle ":

```Java
UUID id;
String name;
String templateType;
DateTime createdAt;
Optional<DateTime> updatedAt;
String createdBy;
int version;
String body;
Optional<String> subject;
Optional<Map<String, Object>> personalisation;
```

### Error codes

Si la demande n'aboutit pas, le client renvoie un `NotificationClientException` contenant le code d'erreur correspondant :

|httpResult|message|réparer|
|:---|:---|:---|
|`400`|`[{`<br>`"error": "ValidationError",`<br>`"message": "id is not a valid UUID"`<br>`}]`|Vérifier l'ID de la notification|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Error: Your system clock must be accurate to within 30 seconds"`<br>`}]`|vérifier l'horloge de votre système|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Invalid token: signature, api token not found"`<br>`}]`|Utilisez la bonne clé API.|
|`404`|`[{`<br>`"error": "NoResultFound",`<br>`"message": "No Result Found"`<br>`}]`|Vérifier l'ID de votre modèle et variante|


## Obtenir tous les modèles

### Méthode

Ceci renvoie la dernière version de tous les modèles.

```java
TemplateList templates = client.getAllTemplates(templateType);
```

### Modificateurs

#### templateType (optionnelles)

Si vous n'utilisez pas `templateType', le client renvoie tous les modèles. Sinon, vous pouvez filtrer par:
- `email`
- `sms`

### Réponse

Si la demande est acceptée, le client renvoie une 'liste de modèles':

```java
List<Template> templates;
```

S'il n'existe aucun modèle pour un type de modèle ou s'il n'existe aucun modèle pour un service, la liste des modèles est vide.

## Générer un modèle de prévisualisation

### Méthode

Ceci génère une version de prévisualisation d'un modèle.

```java
TemplatePreview templatePreview = client.getTemplatePreview(
    templateId,
    personalisation
);
```

Les paramètres du modificateur de personnalisation doivent correspondre aux champs de caractères génériques du modèle actuel. Le client de notification API ignore tout champ supplémentaire dans la méthode.

### Modificateurs

#### templateId (nécessaire)

connectez-vous à votre compte et allez à la page __Modèles__ pour trouver l'ID du modèle.

```
String templateId='f33517ff-2a88-4f6e-b855-c550268ce08a';
```

#### Personnalisation (nécessaire)

Si un modèle comporte des champs réservés à des informations personnalisées telles que le nom ou la date d'application, vous devez fournir leurs valeurs dans une carte. Par exemple :

```java
Map<String, Object> personalisation = new HashMap<>();
personalisation.put("first_name", "Amala");
personalisation.put("application_date", "2018-01-01");
```
Si un modèle n'a pas de champs de remplacement pour les informations personnalisées, vous devez passer dans une carte vide ou 'null'.

### Response

Si la demande au client est acceptée, le client renvoie un `TemplatePreview`:

```java
UUID id;
String templateType;
int version;
String body;
Optional<String> subject;
Optional<String> html;
```

### Codes d'erreur

Si la demande n'aboutit pas, le client renvoie un `NotificationClientException` contenant le code d'erreur correspondant:

|httpResult|message|réparer|
|:---|:---|:---|
|`400`|`[{`<br>`"error": "BadRequestError",`<br>`"message": "Missing personalisation: [PERSONALISATION FIELD]"`<br>`}]`|Vérifier que les arguments de personnalisation de la méthode correspondent aux champs de caractères génériques du modèle|
|`400`|`[{`<br>`"error": "NoResultFound",`<br>`"message": "No result found"`<br>`}]`Vérifier l'ID du modèle|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Error: Your system clock must be accurate to within 30 seconds"`<br>`}]`|Vérifier l'horloge de votre système|
|`403`|`[{`<br>`"error": "AuthError",`<br>`"message": "Invalid token: signature, api token not found"`<br>`}]`|Utilisez la bonne clé API.|

