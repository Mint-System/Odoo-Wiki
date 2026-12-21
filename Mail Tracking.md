---
description: Tracking-Status für jede versendete E-Mail.
forge: github.com
kind: howto
name: mail_tracking
partner: OCA
prev: ./mass-mailing
repo: OCA/mail
title: Mail Tracking
versions:
  - '19.0'
  - '18.0'
---


# Mail Tracking

![icon_oca_app](attachments/icon_oca_app.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a>

## Verwendung

### Nachrichten-Status im Chatter anzeigen

Wenn Sie aus dem Chatter eine Nachricht versendet haben, können Sie den Tracking-Status anzeigen. Klicken Sie dazu im Chatter bei der Nachricht auf das Häckchen neben dem Empfänger.

![](attachments/Mail%20Tracking%20Status.png)

### Status von verfolgten E-Mails anzeigen

Navigieren Sie nach _Einstellungen > Technisch > E-Mails > Tracking emails_. Hier erhalten Sie eine Liste der Statis aller verfolgten E-Mails.

### Events von von verfolgten E-Mails anzeigen

Navigieren Sie nach _Einstellungen > Technisch > E-Mails > Verfolge Vorkommnisse_. Hier erhalten Sie eine Liste der Events aller verfolgten E-Mails.
