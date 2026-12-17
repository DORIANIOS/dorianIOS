# dorianIOS

Une interface façon iPhone / Mac pour Windows 10 et 11 : Dock en verre liquide, Dynamic Island, Centre de contrôle, widgets.

## Télécharger

➡️ **[Télécharger la dernière version](../../releases/latest)** : prends le fichier `dorianIOS-Setup-x.y.z.exe`.

## Installer

1. Lance `dorianIOS-Setup-x.y.z.exe`.
2. Windows affiche « Windows a protégé votre ordinateur », car l'installateur n'est pas signé numériquement :
   clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Un assistant de bienvenue te guide au premier lancement.

Les droits administrateur ne sont pas nécessaires. Pour désinstaller : Paramètres › Applications › dorianIOS.
La barre des tâches Windows revient dès que dorianIOS est fermé, et rien n'est modifié de façon permanente.

## Fonctionnalités

- **Dock Glass** : menu des applications, heure et date, Wi-Fi et son, applications en arrière-plan (bouton ^).
- **Dynamic Island** : musique, minuteur, téléchargements, notifications, volume, batterie.
- **Bulle musique** (à gauche de l'Island) : lecture, aléatoire, répétition, volume du lecteur, arrêt automatique.
- **Bulle Discord** (à droite de l'Island) : couper le micro, mettre en sourdine, volume de Discord, mentions. Une fois Discord relié (Réglages › Dynamic Island) : salon vocal, participants, qui parle, ping, durée et **Raccrocher**.
- **Centre de contrôle** (Ctrl+Alt+C) : Wi-Fi, Bluetooth, luminosité, volume, mixeur par application, minuteur, alimentation.
- **Réglages** façon iOS : flou, couleur du verre, effet liquide, profils, raccourcis.

## Configuration requise

Windows 10 (version 2004 ou plus récente) ou Windows 11, 64 bits. Rien d'autre à installer : tout est inclus.

## Vérifier le fichier

Chaque version publie l'empreinte SHA-256 de l'installateur dans ses notes. Pour la comparer, dans PowerShell :

```powershell
Get-FileHash .\dorianIOS-Setup-1.1.0.exe -Algorithm SHA256
```
