---
title: HR Contract Leaves Domain
description: Changes the method "_get_expected_attendances" in hr_contract/models/hr_employee.py to only take intervals with time_type 'leave' and 'attendance'. 
kind: howto
partner: Mint System
prev: ./hr-holidays
forge: github.com
repo: Mint-System/Odoo-Apps-HR
versions:
  - '19.0'
  - '18.0'
  - '17.0'
name: hr_contract_leaves_domain
---

# HR Contract Leaves Domain

![icon_oms_box](attachments/icons_odoo_mint_system.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a>

## Beschreibung

Odoo reduziert die Soll-Stunden nur bei Feiertagen und Abwesenheiten mit dem Zeittyp "leave". Dieses Modul reduziert die Soll-Stunden auch bei Feiertagen mit dem Zeittyp "attendance" (hinzugefügt durch das Modul "Resource Attendance Time Type"). Das gilt für die Berechnung der Überstunden.

Der Zeittyp "other" reduziert die Soll-Stunden nicht. Er wird zum Beispiel für Homeoffice verwendet.

!!! warning
    Hinweis Odoo 17 und älter: Das Modul hängt von `hr_contract` ab und ändert die Soll-Stunden-Berechnung (`_get_expected_attendances`). Hat ein Mitarbeiter keinen gültigen Vertrag, wird die Standardberechnung verwendet. Dann werden Feiertage mit allen Zeittypen berücksichtigt und Homeoffice-Einträge wie unten beschrieben sind nicht möglich.

!!! warning
    Hinweis Odoo 19: Das Modul `hr_contract` existiert nicht mehr. Verträge sind Teil des Moduls `hr` (Modell `hr.version`). Das Modul hängt von `hr_attendance` ab und ändert zusätzlich die Soll-Stunden der Überstundenregeln. Die Änderung gilt auch für Mitarbeiter ohne Vertrag. Überstunden werden nur berechnet, wenn beim Mitarbeiter ein Überstunden-Regelwerk ("Overtime Ruleset") gesetzt ist.


## Konfiguration

### 1 Stunde frei vor einem Feiertag

- Erfassen Sie in der Liste der gesetzlichen Feiertage  einen neuen Feiertag.
- Legen Sie die Dauer via Start- und Enddatum auf eine Stunde fest.
- Setzen Sie den Zeittyp auf "attendance", damit sich der neue Feiertag von normalen Feiertagen (Typ "leave") unterscheidet. Der Zeittyp darf nicht "other" sein.

### Homeoffice

- Erstellen Sie eine Abwesenheitsart "Homeoffice" mit der Art "Arbeitszeit" (Zeittyp "other").
- Homeoffice-Abwesenheiten reduzieren die Soll-Stunden nicht. Die erfasste Anwesenheit zählt als Arbeitszeit und nicht als Überstunden.

!!! warning
    Hinweis Odoo 19: Nach dem Erfassen oder Ändern eines Feiertags für bestehende Anwesenheiten klicken Sie im Überstunden-Regelwerk auf "Regenerate overtimes", um die Überstunden neu zu berechnen.

