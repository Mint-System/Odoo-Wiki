---
description: Erweitert den Anwesenheitsbericht mit neuen Felder.
forge: github.com
kind: howto
name: hr_holidays_calendar_department
partner: Mint System
prev: ./hr-holidays
repo: Mint-System/Odoo-Apps-HR
title: HR Holidays Calendar Department
versions:
  - '16.0'
  - '14.0'
---


# HR Holidays Calendar Department

![icon_oms_box](attachments/icons_odoo_mint_system.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a>

## Verwendung

### Abteilung auf Abwesenheitsbericht anzeigen

Ist diese Erweiterung installiert stehen auf dem Bericht _Abwesenheiten > Alle Benutzer_ diese Felder neu zur Verfügung:

- **Abteilung**: Abteilung des Benutzers des Abwesenheitseintrags
- **Abwesenheitsart**: Abwesenheitsart des Abwesenheitseintrags
