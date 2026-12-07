# Installer NekoFlow sur Windows

L'installation est tres simple :

1. Ouvre PowerShell.
2. Copie-colle cette commande :

```powershell
$ErrorActionPreference="Stop"; $d="$env:TEMP\NekoFlow-Setup"; New-Item -ItemType Directory -Force $d | Out-Null; Invoke-WebRequest "https://raw.githubusercontent.com/vernayfeuga3840-del/NekoFlow-windows/main/NekoFlow-Windows.zip" -OutFile "$d\NekoFlow.zip"; Expand-Archive "$d\NekoFlow.zip" "$d\Extracted" -Force; & "$d\Extracted\NekoFlow-Windows\install.bat"
```

3. Attends la fin de l'installation.

Ensuite, ferme et rouvre PowerShell et lance :

```powershell
nekoflow
```

Et voila, bon visionnage !
