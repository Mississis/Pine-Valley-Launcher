# Pine Valley Launcher

Pine Valley Launcher is an independent Windows desktop app in development for players on the Pine Valley community server. The goal is to help players sign in with their own Microsoft accounts and keep a separate Minecraft: Java Edition 1.21.1 installation in sync with the server’s Fabric modpack.

**Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.**

## Why the launcher needs Minecraft Services

Players start sign-in from the launcher and authenticate with Microsoft in their default browser. The launcher uses the Xbox authentication flow to request a Minecraft access token. It needs that token to check the signed-in player’s Java Edition entitlement and retrieve their Minecraft profile, including their player name and UUID.

The launcher requires a valid entitlement and profile before it will allow play. It provides no offline authentication bypass.

## Development status

The Windows test build includes the main screen, a settings preview, and Microsoft sign-in. In testing, browser sign-in completed, but Minecraft Services returned HTTP 403 when the launcher requested a Minecraft access token. End-to-end sign-in, entitlement checks, and profile retrieval remain unverified.

Game installation, Fabric setup, modpack updates, and joining the server are planned features. There is no public download yet.

## Account privacy

- Players enter their password on Microsoft’s sign-in page. The launcher does not collect or store passwords.
- The launcher is designed to encrypt the local Microsoft authentication cache using Windows Data Protection API (DPAPI) for the current Windows user. Xbox and Minecraft tokens are held in memory only.
- Signing out clears the launcher’s local account cache. The browser may remain signed in to Microsoft.

## Game files and modpack updates

The planned installer will obtain original game files from official sources and keep the server installation separate from the player’s existing game folders. The project will distribute only modpack content it has permission to share. The updater will download managed files over HTTPS and verify their SHA-256 hashes before installation.

This page provides project information only. It contains no game files, launcher binaries, or source code.

[Minecraft EULA](https://www.minecraft.net/en-us/eula) · [Minecraft Usage Guidelines](https://www.minecraft.net/en-us/usage-guidelines)
