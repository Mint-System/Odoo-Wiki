---
title: Sale Order Sale Partner Default
description: Defaultwert für Verkaufsadresse auf Verkaufsauftrag festlegen
kind: howto
partner: Mint-System
prev: ./sale
forge: github.com
repo: Mint-System/Odoo-Apps-Sale-Workflow
versions:
  - '20.0'
name: sale_order_sale_partner_default
---

# Sale Order Sale Partner Default

![icon_oms_box](attachments/icons_odoo_mint_system.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a>

## Beschreibung

Diese Erweiterung ergänzt das Modul _Sale Order Sale Partner_ um die Möglichkeit, als Defaultwert zwischen "Leer" und "Lieferadresse des Kunden" wählen zu können.

## Verwendung

Legen Sie unter _Verkauf > Konfiguration > Einstellungen > Angebote & Aufträge > Standard-Verkaufskontakt_ den Defaultwert fest.
