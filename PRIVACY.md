# Ether Launcher — Privacy information

Scope: development build 0.1.0-alpha.8, Windows desktop launcher.

## Account authentication

Ether uses Microsoft device-code sign-in and exchanges authentication tokens with Microsoft, Xbox Live, Xbox XSTS and Minecraft Services. Credentials are entered in Microsoft's browser experience, not Ether. The launcher receives the Minecraft profile name and ID, session access token and, when available, Xbox user ID. The current implementation keeps the game account session in process memory and does not intentionally persist account tokens to launcher settings. Signing out clears the in-memory account reference but does not revoke existing Microsoft authorization.

## Local information

Ether stores preferences locally, including game and Java paths, allocated RAM, application client ID and optional update/network settings. Game files and logs are stored locally. Authentication diagnostics filter recognized error codes instead of recording raw response bodies; captured game output is subject to access-token redaction. Minecraft, mods and third-party runtimes may generate their own logs; review logs before sharing.

## External services

Ether connects to authentication services and game/runtime download providers. Configured modpack manifests may specify additional HTTPS hosts. These services receive normal network request information, including IP addresses, and their own privacy policies apply. The current launcher has no dedicated analytics or advertising integration. Future features require separate privacy review.

- Microsoft privacy statement: https://privacy.microsoft.com/privacystatement
- Minecraft legal information: https://www.minecraft.net/en-us/terms

## User controls and contact

Users can sign out, manage account permissions through Microsoft, and remove local Ether settings and logs while the launcher is closed. Back up local saves before removing game files. Privacy questions may be submitted through repository Issues. Never post passwords, tokens, device codes or personal information in public issues.

This describes the current alpha implementation, not Microsoft or Mojang approval, and should be updated when data handling changes.
