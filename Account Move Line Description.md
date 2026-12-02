---
description: Produktname ohne Referenz in Beschreibung Rechnungszeile übertragen.
forge: github.com
kind: howto
name: account_move_line_description
partner: Mint System
prev: ./invoicing
repo: Mint-System/Odoo-Apps-Account-Invoicing
title: Account Move Line Description
versions:
  - '19.0'
  - '17.0'
  - '15.0'
---


# Account Move Line Description

![icon_oms_box](attachments/icons_odoo_mint_system.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a>

## Beschreibung

Odoo erstellt die Beschreibung einer Rechnungszeile aus der internen Referenz und dem Produktnamen, zum Beispiel "[TD01] Schreibtisch".

Mit dieser Erweiterung fällt die interne Referenz weg, wenn das Produkt keine Verkaufs- und keine Einkaufsbeschreibung hat. Die Rechnungszeile zeigt dann nur den Produktnamen, zum Beispiel "Schreibtisch".

Hat das Produkt eine Verkaufs- oder Einkaufsbeschreibung, bleibt die Standardbeschreibung von Odoo unverändert: Referenz, Produktname und Beschreibung.

