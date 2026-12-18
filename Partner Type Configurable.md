---
title: Partner Type Configurable
description: Erweitert Adresstypen um konfigurierbare Optionen.
kind: howto
partner: Mint-System
prev: ./contacts
forge: github.com
repo: Mint-System/Odoo-Apps-Partner-Contact
versions:
  - '20.0'
name: partner_type_configurable
---

# Partner Type Configurable

![icon_oms_box](attachments/icons_odoo_mint_system.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a>

## Beschreibung

Mit diesem Modul kann man die Auswahl des Adresstyps bei Kontakten (Kontakt, Rechnung, Lieferung, Andere, Verkaufsadresse) um eigene, frei konfigurierbare Typen erweitern.


## Verwendung

Legen Sie Adresstypen unter _Kontakte > Konfiguration > Adresstypen_ mit Name, technischem Code und Reihenfolge an. Die neuen Typen stehen sofort in der Adressauswahl zur Verfügung, ohne die Seite neu laden zu müssen.

Die Codes müssen eindeutig sein, dürfen keine Standardtypen überschreiben und nur Buchstaben, Ziffern und `_` enthalten.
Adresstypen, die von Kontakten verwendet werden, können weder gelöscht noch im Code geändert werden.
