---
title: Auth Keycloak Session
description: Übersetzt Keycloak Token zu Odoo Session.
kind: howto
partner: Mint-System
prev: ./settings-login
forge: github.com
repo: Mint-System/Odoo-Apps-Server-Auth
versions:
  - '18.0'
name: auth_keycloak_session
---

# Auth Keycloak Session

![icon_oms_box](attachments/icons_odoo_mint_system.png)

{{ $frontmatter.description }}

Technischer Name: {{ $frontmatter.name }}\
Repository: <a v-bind:href="`https://${$frontmatter.forge}/${$frontmatter.repo}/tree/${$frontmatter.versions[0]}/${$frontmatter.name}`">https://{{ $frontmatter.forge }}/{{ $frontmatter.repo }}/tree/{{ $frontmatter.versions[0] }}/{{ $frontmatter.name }}</a>

## Beschreibung

Stellt eine HTTP-Route `/keycloak/session` bereit, um aus einem Keycloak JWT-Token ein Session Cookie für Odoo zu erstellen. Odoo validiert das JWT-Token mit Keycloak JWKS-Endpoint.