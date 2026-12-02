---
description: Datum für Ende Support, Verkauf und Bestand auf Produkt festlegen.
forge: github.com
kind: howto
name: product_end_of_life_dates
partner: Mint System
prev: ./product
repo: Mint-System/Odoo-Apps-Product-Attribute
title: Product End Of Life Dates
versions:
  - '19.0'
  - '17.0'
  - '15.0'
---


# Product End Of Life Dates

![icon_oms_box](attachments/icons_odoo_mint_system.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a>

## Verwendung

### EOL-Daten auf Produkt festlegen

Navigieren Sie nach _Lager > Produkte > Produkte_ und zeigen Sie ein Produkt an. In den Felder _EoS_, _EoL Announcment_ und _EoL/S_ können Sie ein entsprechendes Datum festlegen.

### Lagerbericht mit EOL-Daten anzeigen

Navigieren Sie nach _Lager > Berichtswesen > Lagerbericht_. Die Bestandszeilen werden mit den EOL-Daten aufgeführt.

![](attachments/Product%20End%20Of%20Life%20Dates.png)
