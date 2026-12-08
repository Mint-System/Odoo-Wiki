---
description: Zeiterfassungsbericht für Rechnung.
forge: github.com
kind: howto
name: account_sale_timesheet_report
partner: Mint System
prev: ./accounting
repo: Mint-System/Odoo-Apps-Account-Financial-Reporting
title: Account Sale Timesheet Report
versions:
  - '17.0'
  - '15.0'
---


# Account Sale Timesheet Report

![icon_oms_box](attachments/icons_odoo_mint_system.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a>

## Bericht

### Arbeitsrapport für Rechnung erstellen

Mit dieser Erweiterung können Sie einen Arbeitsrapport direkt auf der Rechnung drucken. Navigieren Sie zu einer Rechnung via _Rechnungsstellung > Kunden > Rechnungen_ und klicken Sie auf _Drucken > Arbeitsrapport_.

![](attachments/Account%20Sale%20Timesheet%20Report%20Example.png)

![](attachments/Account%20Sale%20Timesheet%20Report%20Example%20Summary.png)

Derselbe Bericht wird an die Rechnung angehängt, sofern die Rechnung mit Zeiterfassungseinträgen verknüpft ist.

### Arbeitsrapport für Verkaufsauftrag erstellen

Der Arbeitsrapport kann ebenfalls direkt auf einem Verkaufsauftrag gedruckt werden, zum Beispiel um dem Kunden vor der Rechnungsstellung die geleisteten Stunden zu zeigen. Navigieren Sie zu einem Verkaufsauftrag via _Verkauf > Aufträge > Aufträge_ und klicken Sie auf _Drucken > Arbeitsrapport_. Der Bericht enthält alle Zeiterfassungseinträge, die mit den Auftragspositionen verknüpft sind, unabhängig davon, ob sie bereits verrechnet wurden. Die Einträge sind nach Auftragsposition gruppiert, und die Auftragsübersicht zeigt pro Position die bestellten, verrechneten und verbleibenden Stunden.
