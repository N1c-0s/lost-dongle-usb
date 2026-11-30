# Tri des dongles USB

Assistant web pour trier un tiroir de dongles USB : il reconnaît chaque dongle à partir de son identifiant (VID:PID), puis guide pas à pas vers sa seconde vie (réappairer, garder, revendre, donner, projet, recyclage DEEE).

**En ligne :** https://n1c-0s.github.io/lost-dongle-usb/ (GitHub Pages) · https://tri-dongles-usb.netlify.app (Netlify)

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

Récepteurs Logitech (Unifying, Bolt, Lightspeed, Nano), Microsoft, Xbox, gaming (Corsair, Razer, SteelSeries), clés Bluetooth, clés WiFi, clés TNT RTL-SDR, adaptateurs Ethernet, cartes son USB. Un ID absent de la base est classé d'après son nom et sa catégorie (ex. « GM180 Wireless Mouse » → récepteur de souris), sinon d'après son fabricant ; webcams, lecteurs d'empreintes et hubs sont écartés. Liens de recherche directe (linux-hardware.org, OEMDrivers, web).

## Technique

Une seule page statique, `index.html`, sans dépendance ni serveur : tout est analysé dans le navigateur.
