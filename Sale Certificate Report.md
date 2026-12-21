---
title: Sale Certificate Report
description: 
kind: howto
partner: Mint-System
prev: ./sale
forge: github.com
repo: Mint-System/Odoo-Apps-Sale-Workflow
versions:
  - '20.0'
name: sale_certificate_report
---

# Sale Certificate Report

![icon_oms_box](attachments/icons_odoo_mint_system.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a>


## Beschreibung

Mit dieser Erweiterung kann ein Analysezertifikat (Certificate of Analysis) aus einem Verkaufsauftrag erstellt werden. Für jede Charge, die auf einer Auslieferung des Auftrags erfasst ist, wird eine eigene Berichtsseite erzeugt mit:

- Kopfdaten: Produkt, Artikelnr., Chargen-Nr., Lieferschein-Nr., Kunden-Nr., Kundenreferenz, Auftrags-Nr. und Datum
- Messwerten aus den Qualitätsprüfungen der Charge: Merkmal, Prüfmethode, Einheit, Ist-Wert sowie untere und obere Grenze

Berücksichtigt werden nur Prüfungen vom Typ _Messung_ mit dem Status _bestanden_ oder _fehlgeschlagen_. Gibt es pro Kontrollpunkt mehrere Prüfungen, wird jeweils die neueste verwendet.


## Verwendung

Erfassen Sie zunächst Kontrollpunkte vom Typ )_Messung_ (Titel, Notiz als Prüfmethode, Einheit, Toleranzen).
Führen Sie dann die Qualitätsprüfungen für die Chargen durch.
Bestätigen Sie den Verkaufsauftrag und weisen Sie Chargen auf der Auslieferung zu. Klicken Sie im Verkaufsauftrag auf _Qualitätszertifikat_  oder rufen Sie den Bericht über _Drucken › Sale Quality Report_ auf.


