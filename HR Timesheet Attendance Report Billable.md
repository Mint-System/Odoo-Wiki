---
title: HR Timesheet Attendance Report Billable
description: Abrechnenbare, nicht abrechenbare und interne Stunden dem Standardstundenzettel hinzufügen.
kind: howto
partner: Mint System
prev: ./hr-timesheet
forge: github.com
repo: Mint-System/Odoo-Apps-HR
versions:
  - '17.0'
name: hr_timesheet_attendance_report_billable
---

# HR Timesheet Attendance Report Billable

![icon_oms_box](attachments/icons_odoo_mint_system.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a>

## Beschreibung

Dieses Modul erweitert den Standardbericht _Analyse von Zeiterfassung/Anwesenheiten_ in der Zeiterfassung um drei Felder, welche die jeweiligen Zeiterfassungsstunden nach den Kategorien "abrechenbar", "nicht abrechenbar" oder "intern" zusammenfassen. 

Die Gruppierung erfolgt anhand der folgenden Kriterien:

- Mit Verkaufsauftrag und `timesheet_invoice_type` != "nicht abrechenbar" > "abrechenbar" 
- Mit Verkaufsauftrag und `timesheet_invoice_type` == "nicht abrechenbar" > "nicht abrechenbar" 
- Ohne Verkaufsauftrag > "intern"
