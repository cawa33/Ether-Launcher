# Ether Launcher

**Independent Minecraft Java Edition launcher for the Ether multiplayer project.**

Ether is a Windows desktop launcher intended to simplify installation, updates and access to a private, non-commercial modded Minecraft community. The project is currently in early alpha development.

## Current development build

Version: **0.1.0-alpha.8**

- Windows x64, C# / .NET 8 / WPF.
- Automated installation and verification of Minecraft Java Edition 1.20.1, Java 17 and Forge 47.4.29.
- Configurable memory allocation and separate game directory.
- Manifest-based modpack downloads over HTTPS with SHA-256 verification.
- Microsoft device-code sign-in, followed by Xbox Live and XSTS authentication.
- Independent Java launch implementation and local game diagnostics.

## Authentication and API access

Ether is designed to use its own Microsoft application registration. Users sign in through Microsoft's browser-based device-code flow; Ether does not ask for Microsoft passwords. Xbox authentication has succeeded in testing, but Minecraft Services currently rejects the application's request with HTTP 403. Minecraft API approval is being requested. End-to-end sign-in and independent game launch have not yet been verified.

Ether requires legitimate access to Minecraft Java Edition and a valid Minecraft profile. It is not intended to bypass game ownership, family settings or service access restrictions.

## Development status

The installer and Windows build have been tested separately. The story modpack, integrated networking and launcher self-updates are planned or experimental and are not included as finished features in the current public description.

## Privacy and support

See [Privacy information](PRIVACY.md) for the current alpha's data handling and [Development changelog](CHANGELOG.md) for version history. Use the Issues tab of this repository for project questions or privacy inquiries. Do not post credentials, device codes, tokens or private logs.

## Disclaimer

Ether is an independent fan project, not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft. Minecraft and associated trademarks belong to their respective owners.

This repository is intended as a public project information page; the application source and binary releases are not included in this initial publication package.
