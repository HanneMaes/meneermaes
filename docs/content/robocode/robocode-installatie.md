---
title: Installatie
created: 2026-06-09 10:05:52 +0200
last_modified: 2026-11-30 10:56:56 +0100
---

# Optie 1: Normale Installatie

1. Surf naar [https://github.com/robocode-dev/tank-royale/releases](https://github.com/robocode-dev/tank-royale/releases)
2. Download het **Windows .MSI** bestand
  ![download-msi](images/download-msi.png){: .frame }  
3. Ga naar je **Downloads folder** en **dubbelklik het .MSI-bestand**.

# Optie 2: Portable Installatie 

1. Surf naar [https://github.com/robocode-dev/tank-royale/releases](https://github.com/robocode-dev/tank-royale/releases)
2. Download **Portable JAR File**  
  ![download-portable-jar](images/download-portable-jar.png){: .frame }  
3. Open **PowerShell** en voer dit commando uit: `java -jar robocode-tankroyale-gui-1.4.0.jar`

# Optie 3: Command Line Installatie

[Installatie & 1e gevecht](https://robocode.dev/tutorial/getting-started.html)

## Errors & Fixes
### ModuleNotFoundError: No module named 'robocode_tank_royale'
Python kan de module `robocode_tank_royale` niet vinden.

**Fix:** installeerd de `robocode_tank_royale` package.
1. Open **PowerShell** en voor dit command uit: `pip install robocode-tank-royale`
2. `python -c "from robocode_tank_royale.bot_api.bot import Bot; print('OK')"`, als je `OK` ziet is de package geinstalleerd
3. **Herstart** Robocode
