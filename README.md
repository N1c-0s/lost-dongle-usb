# Tri des dongles USB

Assistant web pour trier un tiroir de dongles USB : il reconnaît chaque dongle à partir de son identifiant (VID:PID), puis guide pas à pas vers sa seconde vie (réappairer, garder, revendre, donner, projet, recyclage DEEE).

**En ligne :** https://n1c-0s.github.io/lost-dongle-usb/

## Reconnaître ses dongles

- **Windows (tous d'un coup)** : dans le Terminal, lancer
  ```powershell
  Get-PnpDevice -PresentOnly | ? InstanceId -like 'USB\VID_*' | % { "$($_.InstanceId)  $($_.Class)  $($_.FriendlyName)" } | Set-Clipboard
  ```
  puis coller le résultat dans la page.
- **Mac** : `system_profiler SPUSBDataType | pbcopy`
- **Linux** : `lsusb`
- Ou à l'œil, ou par détection WebHID dans Chrome/Edge (récepteurs de souris, claviers, manettes).

## Ce qui est reconnu

Récepteurs Logitech (Unifying, Bolt, Lightspeed, Nano), Microsoft, Nacon, Xbox, gaming (Corsair, Razer, SteelSeries), clés Bluetooth, clés WiFi, clés TNT RTL-SDR, adaptateurs Ethernet, cartes son USB. Un ID absent de la base est classé d'après son nom et sa catégorie (ex. « GM180 Wireless Mouse » → récepteur de souris), sinon d'après son fabricant ; webcams, lecteurs d'empreintes et hubs sont écartés. Liens de recherche directe (linux-hardware.org, Driver Fusion, web).

## Technique

Une page statique, `index.html`, sans dépendance ni serveur : tout est analysé dans le navigateur.

`usb-ids.txt` est un extrait (fabricants et appareils) du fichier `usb.ids` du [USB ID Repository](http://www.linux-usb.org/usb-ids.html), la base utilisée par `lsusb`. La page le charge au démarrage pour nommer n'importe quel VID:PID connu. Les informations envoyées par l'appareil branché (nom, catégorie Windows, type souris/clavier) priment sur la base en cas de désaccord.

Mettre la base à jour :

```sh
curl -sL http://www.linux-usb.org/usb.ids | awk '/^# List of known device classes/{exit} /^# (Version|Date)/ || /^[0-9a-f]{4}  / || /^\t[0-9a-f]{4}  /' > usb-ids.txt
```
