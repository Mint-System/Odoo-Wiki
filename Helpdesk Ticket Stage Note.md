---
title: Helpdesk Ticket Stage Note
description: Prompt for a chatter text at specific stage changes.
kind: howto
partner: Mint-System
prev: ./helpdesk
forge: github.com
repo: Mint-System/Odoo-Apps-Helpdesk
versions:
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

Set stages in the customer service team settings at which a dialog should open that contains an open text field.

The text entered in the field will be posted as a log in the chatter to follow specific stage changes.