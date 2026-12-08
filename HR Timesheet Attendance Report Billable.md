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

Dieses Modul erweitert den Standardbericht _Analyse von Zeiterfassung/Anwesenheiten_ in der Zeiterfassung um Felder, welche die Zeiterfassungsstunden nach den Kategorien "abrechenbar", "nicht abrechenbar", "Kulanz" oder "intern" zusammenfassen. Zusätzlich gibt es das Feld "Total abrechenbar" (abrechenbar + nicht abrechenbar) sowie zu jeder Kategorie den Anteil in Prozent an den gesamten Zeiterfassungsstunden.

Die Gruppierung erfolgt anhand der folgenden Kriterien:

- Mit Verkaufsauftragsposition und `timesheet_invoice_type` != "nicht abrechenbar" > "abrechenbar"
- Mit Verkaufsauftragsposition, `timesheet_invoice_type` == "nicht abrechenbar" und Produkt mit interner Referenz ungleich "KUL" > "nicht abrechenbar"
- Mit Verkaufsauftragsposition, `timesheet_invoice_type` == "nicht abrechenbar" und Produkt mit interner Referenz "KUL" > "Kulanz"
- Ohne Verkaufsauftragsposition > "intern"

!!! warning
	Hinweis: Zeiterfassungen auf Verkaufsauftragspositionen mit Preis 0 gelten als "nicht abrechenbar" (Modul `sale_timesheet_billable_price`).

Die Prozentwerte werden aus den Summen berechnet und nicht als Durchschnitt der Tageswerte. So stimmen sie auch bei einer Gruppierung nach Woche, Monat oder Mitarbeitenden.