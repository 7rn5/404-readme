# 404 NotFound — User Guide

This repository contains public, user-facing documentation for 404 NotFound. It describes module capabilities, visible settings, account linking and access requirements. It intentionally omits internal classes, mixins, packet formats, private service URLs and implementation recipes.

## Documentation

- [Module catalogue](./modules.md)
- [Account and UUID guide](./accounts.md)

## Supported versions

- Minecraft Java Edition 1.21.1
- Minecraft Java Edition 1.21.4

Use the JAR matching your Minecraft version.

## Account linking

Sign in to the 404 website, open **Minecraft accounts**, and enter the Minecraft Java profile name (MCID). The account service resolves the official profile UUID and checks it before saving.

Each 404 account can link **up to two Minecraft Java accounts**. A Minecraft UUID can be linked to only one 404 account at a time. Linked profiles can be removed from the account panel.

## Authentication and AI

The client uses the active Minecraft Java session. The account service verifies that session with Minecraft Services and resolves the UUID on the server; a UUID typed into the client is not accepted as proof of identity.

AI requires a linked, verified Minecraft UUID and an active **Ultimate** or **Dev** plan. The account service checks this for every request before forwarding it to the AI service.

## Downloads

JAR files are not hosted as public repository attachments. Use the authenticated download area so the account service can check the 404 account and its active plan before serving a release.

## Security notes

- HWID binding is not used for client authentication.
- Minecraft access tokens are sent only over HTTPS for server-side verification. Never share them or paste them into support messages.
- The public website contains only the public account API address. The private AI service URL and internal secret are stored in Cloudflare Worker secrets.
- A UUID is an account identifier, not a password. Authentication relies on verification of the live Minecraft session.
