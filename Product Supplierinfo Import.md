---
title: Product Supplierinfo Import
description: Importiert Lieferanten-Preisliste aus Excel-Liste. 
kind: howto
partner: Mint-System
prev: ./purchase
forge: github.com
repo: Mint-System/Odoo-Apps-Purchase-Workflow
versions:
  - '20.0'
name: product_supplierinfo_import
---

# Product Supplierinfo Import

![icon_oms_box](attachments/icons_odoo_mint_system.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a><!--\
Runboat: <a v-bind:href="`https://runboat.odoo-community.org/builds?repo=${$frontmatter.repo}`">https://runboat.odoo-community.org/builds?repo={{ $frontmatter.repo }}</a>-->

## Beschreibung

Mit dieser Erweiterung kann man Lieferantenpreislisten aus einer Excel-Datei importieren. Die Produkte werden anhand der internen Referenz zugeordnet. Die Excel-Liste enthält die Preise und legt aus einer Monatsangabe im Header die Gültigkeit fest: Start- und Enddatum sind der erste und der letzte Tag des angegebenen Monats. Bestehende Preise für denselben Lieferanten, dasselbe Produkt und denselben Zeitraum werden aktualisiert. Preise für andere Zeiträume bleiben erhalten.

## Verwendung

Aktivieren Sie beim Lieferanten im Tab "Verkauf & Einkauf" die Option _Für Preislistenimport verwenden_. Anschliessend unter _Einkauf > Konfiguration > Lieferantenpreislisten_ auf _Hochladen_ klicken, die Excel-Datei auswählen und _Importieren_ klicken. Lieferant und Währung (CHF) sind vorausgefüllt und können angepasst werden. Nach dem Import zeigt eine Meldung die Anzahl erstellter und aktualisierter Preise sowie nicht gefundene Artikelnummern an. Danach wird die Liste der importierten Preise geöffnet.

