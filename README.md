# LOW CLIENT

LOW CLIENT is a free Windows launcher for **Minecraft: Java Edition**, with Vanilla and Fabric profiles, real Microsoft sign-in, offline accounts, full theme control and an in-game Fabric menu mod.

- **Website:** https://lowclient.vercel.app
- **Download (latest):** https://github.com/greninja43434/Low-Client/releases/latest
- **Privacy:** https://lowclient.vercel.app/privacy.html
- **Terms:** https://lowclient.vercel.app/terms.html
- **Report a bug:** https://github.com/greninja43434/Low-Client/issues

## Features

- **Real Microsoft sign-in** in the launcher. You sign in in your browser on Microsoft's own page; LOW CLIENT never sees your password. The launcher uses the official Microsoft, Xbox Live and Minecraft sign-in flow and checks game ownership before the account can launch.
- **Offline accounts** for singleplayer and offline-mode servers. No password.
- **Vanilla and Fabric** profiles. LOW CLIENT downloads the official game files from Mojang (with hash checks), finds Java 21+ and starts the game.
- **In-game Fabric menu mod** (1.21.11, 1.21.4, 1.21). Press Right Shift in the game to open the LOW CLIENT menu: HUD modules, crosshair settings, and a drag editor for HUD positions.
- **Themes:** six full-colour presets (magenta, rose, violet, ember, ocean, forest) or custom accent, background, panel and text colours.
- **Mods and folders:** enable/disable mod jars, import mods, open the game or mods folder; existing `.minecraft` instances are detected.

## Requirements

- Windows 10 or 11 (64-bit)
- Java 21 or newer (for example Adoptium Temurin 21)
- Internet connection for the first launch

## Microsoft sign-in (details for reviewers)

- Public client (no client secret), Authorization Code flow with PKCE, loopback redirect `http://localhost/callback` (`Mobile and desktop applications` platform; Microsoft ignores the port for `localhost`). Allow public client flows: Yes.
- Authority: `https://login.microsoftonline.com/consumers/oauth2/v2.0` (personal Microsoft accounts). Scopes: `XboxLive.signin offline_access`.
- Flow: Microsoft token, then Xbox Live (`user.auth.xboxlive.com`), then XSTS (`rp://api.minecraftservices.com/`), then `api.minecraftservices.com/authentication/login_with_xbox`, ownership check (`/entitlements/mcstore`) and profile (`/minecraft/profile`).
- Passwords are typed only on Microsoft's sign-in page. Refresh tokens and Minecraft tokens are stored encrypted on the player's PC (Windows DPAPI, `%APPDATA%\LOW CLIENT\microsoft-accounts.dat`) and are never sent to the project. The UI receives only account id, name, UUID and skin.
- A new app ID must be approved by Mojang before the Minecraft step accepts logins.

## Releases

Releases are published on the [Releases page](https://github.com/greninja43434/Low-Client/releases). The website reads them live, so every new release appears there automatically with its description and installer.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
