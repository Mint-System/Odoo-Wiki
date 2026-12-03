---
title: Helpdesk Ticket PureICT
description: Change Management relatierte Felder zum Ticket hinzufügen.
kind: howto
partner: Mint-System
prev: ./helpdesk
forge: github.com
repo: Mint-System/Odoo-Apps-Helpdesk
versions:
  - '19.0'
  - '18.0'
  - '17.0'
name: helpdesk_ticket_pureict
---

# Helpdesk Ticket PureICT

![icon_oms_box](attachments/icons_odoo_mint_system.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a><!--\
Runboat: <a v-bind:href="`https://runboat.odoo-community.org/builds?repo=${$frontmatter.repo}`">https://runboat.odoo-community.org/builds?repo={{ $frontmatter.repo }}</a>-->

## Beschreibung

Der Bereich _Change-Management_ im Ticketformular enthält die Felder, die zur Beschreibung einer Änderung erforderlich sind: Kategorie, Grund, Risiko, Auswirkungen, Implementierungsplan, Rollback-Plan, Testplan sowie das geplante Ausführungsdatum.
