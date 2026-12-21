---
description: Mailgun Events mit Webhook in Odoo empfangen.
forge: github.com
kind: howto
name: mail_tracking_mailgun
partner: OCA
prev: ./mass-mailing
repo: OCA/mail
title: Mail Tracking Mailgun
versions:
  - '19.0'
  - '18.0'
---


# Mail Tracking Mailgun

![icon_oca_app](attachments/icon_oca_app.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a>

## Konfiguration

### Mailgun-Webhooks aktivieren

Öffnen Sie die [Mailgun App](https://app.eu.mailgun.com) und erstellen Sie einen neuen API-Key mit Beschreibung _Odoo_. Navigieren Sie nach _Einstellungen > Allgemeine Einstellungen > Diskussion_ und aktivieren Sie die Option _Enable mail tracking with Mailgun_. Kopieren Sie den Schlüssel in das Feld _Mailgun API key_. Wenn ihre Mailgun-Domain in der EU liegt, müssen Sie zusätzlich diese Informationen eingeben:

- **Mailgun domain**: Mailgun-Domain `mg.example.com`
- **Mailgun API endpoint**: API-Endpunkt `https://api.eu.mailgun.net`
- **Mailgun webhooks domain**: Odoo Url `https://odoo.exampe.com`

Wählen Sie _Register Mailgun webhooks_. Wenn die Aktion erfolgreich war, können Sie _Webhooks_-Seite in der Mailgun App anzeigen: `https://app.eu.mailgun.com/mg/sending/mg.example.com/webhooks`

![](attachments/Mail%20Tracking%20Mailgun%20Webhooks.png)

Wenn alles korrekt funktioniert hat, erscheinen hier die benötigten Webhook-Einträge.

### Mailgun-Webhooks deaktivieren

Navigieren Sie nach _Einstellungen > Allgemeine Einstellungen > Diskussion_ und wählen Sie _Unregister Mailgun webhooks_.

## Verwendung

### Mailgun-Status synchronisieren

Wenn Sie den [Nachrichten-Status im Chatter anzeigen](Mail%20Tracking.md#Nachrichten-Status%20im%20Chatter%20anzeigen) finden Sie eine Aktion _Re-Sync Mailgun_.

## Troubleshooting

## Not found for url

**Problem**

Bei der Aktion _Register Mailgun webhooks_ erscheint eine Fehlermeldung:

```
requests.exceptions.HTTPError: 404 Client Error: Not Found for url: https://api.mailgun.net/v3/domains/example.com/webhooks
```

**Lösung**

Wenn die Mail-Domain von der Odoo-Domain abweicht, geben Sie im Feld _Mailgun domain_ die entsprechende Mail-Domain ein.
