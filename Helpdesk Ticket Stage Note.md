---
title: Helpdesk Ticket Stage Note
description: Fragt beim Phasenwechsel eines Tickets nach einer Notiz.
kind: howto
partner: Mint-System
prev: ./helpdesk
forge: github.com
repo: Mint-System/Odoo-Apps-Helpdesk
versions:
  - '19.0'
  - '17.0'
name: helpdesk_ticket_stage_note
---

# Helpdesk Ticket Stage Note

![icon_oms_box](attachments/icons_odoo_mint_system.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a><!--\
Runboat: <a v-bind:href="`https://runboat.odoo-community.org/builds?repo=${$frontmatter.repo}`">https://runboat.odoo-community.org/builds?repo={{ $frontmatter.repo }}</a>-->

## Beschreibung

Mit dieser Erweiterung lässt sich pro Helpdesk-Team festlegen, bei welchen Phasen eine Begründung nötig ist. Dazu wählt man in den Team-Einstellungen unter _Notiz verlangen_ eine oder mehrere Phasen aus. Wird ein Ticket dieses Teams in eine dieser Phasen gesetzt, öffnet sich ein Dialog zur Eingabe einer Notiz.

Der Dialog erscheint sowohl beim Verschieben eines Tckets in der Kanban-Ansicht als auch beim Ändern der Phase im Ticket-Formular. Die Phase und die Notiz werden gemeinsam gespeichert, und die Notiz erscheint als interne Notiz im Chatter des Tickets. Bricht man den Dialog ab, bleibt das Ticket in seiner bisherigen Phase.

Die Einstellung gilt nur für das jeweilige Team. Teilen sich mehrere Teams dieselben Phasen, erscheint der Dialog nur bei Tickets der Teams, die diese Phasen ausgewählt haben.