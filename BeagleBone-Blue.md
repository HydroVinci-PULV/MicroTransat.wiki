# Introduction

Au sein de ce wiki sur le [BeagleBone Blue](https://beagleboard.org/blue) vous trouverez :

- une présentation du [SBC](https://fr.wikipedia.org/wiki/Ordinateur_%C3%A0_carte_unique) [BeagleBone Blue](https://beagleboard.org/blue) de [BeagleBoard](https://beagleboard.org/)
- Comment préparer la carte à recevoir [Ardupilot](https://ardupilot.org/)
- Comment installer [Ardupilot](https://ardupilot.org/).

# Présentation

![image](https://user-images.githubusercontent.com/25278917/154488564-a88f18e2-3991-4f58-a924-0fac925ae58c.png)

Le [BeagleBone Blue](https://beagleboard.org/blue) (BBB) est un ordinateur tout-en-un basé sur Linux pour la robotique développé par [BeagleBoard](https://beagleboard.org/).

Entièrement open source et activement soutenu par une forte communauté, la performance en temps réel, la mise en réseau flexible, le riche ensemble de capacités orientées robotique et la compatibilité avec Ardupilot et ROS nous ont convaincus que cette carte serait un atout pour la construction du bateau.

## Fiche technique

![beagle-bone-blue-annotated-removebg-preview](https://user-images.githubusercontent.com/25278917/154503607-5197f43c-c4e9-45d0-a9ea-20b1eeabe7e0.png)

<table>
    <tr>
        <td>Type</td>
        <td>Nom</td>
        <td>Détails</td>
    </tr>
    <tr>
        <td>Processeur</td>
        <td><a href="octavosystems.com/octavo_products/osd335x/">Octavo Systems OSD3358</a></td>
        <td><ul><li>AM335x 1GHz ARM® Cortex-A8</li><li>NEON floating point accelerator</li><li>2x PRU 32-bit 200MHz microcontrollers</li><li>TPS65217C PMI</li></ul></td>
    </tr>
    <tr>
        <td>GPU</td>
        <td>PowerVR</td>
        <td>PowerVR SGX530 2/1 cores (intégré dans le SOC)</td>
    </tr>
    <tr>
        <td>RAM</td>
        <td>DDR3</td>
        <td>512MB à 800MHz</td>
    </tr>
    <tr>
        <td>Stockage</td>
        <td>eMMC</td>
        <td>4 Go 8-bit</td>
    </tr>
    <tr>
        <td>USB Client</td>
        <td>USB 2.0</td>
        <td>interface `usb0` via microUSB</td>
    </tr>
    <tr>
        <td>USB Host</td>
        <td>USB 2.0</td>
        <td>interface `usb1` via USB A Femelle : 500 mA</td>
    </tr>
    <tr>
        <td>Wifi</td>
        <td>WiLink 1835</td>
        <td><ul><li>802.11 b/g/n 2.4GHz</li><li>Modes :</li><ul><li>2x2 MIMO</li><li>Access Point</li><li>Smart Config</li><li>STA</li><li>Wifi Direct</li><li>Mesh (802.11s)</li></ul></ul></td>
    </tr>
    <tr>
        <td>Bluetooth</td>
        <td>WiLink 1835</td>
        <td>Bluetooth 4.1 BLE</td>
    </tr>
<tr>
    <td rowspan="5">Ports série</td>
    <td><code>UART0</code></td>
    <td rowspan="3">connecteur 4 pin JST-SH</td>
  </tr>
  <tr>
    <td><code>UART1</code></td>
  </tr>
  <tr>
    <td><code>UART5</code></td>
  </tr>
<tr>
<td><code>UART6</code></td>
<td>connecteur 6 pin JST-SH (style connecteur EM-506 GPS)</td>
</tr>
<tr>
<td><code>UART4</code> RX</td>
<td>connecteur 3 pin DSM2 (JST-SH)</td>
</tr>
<tr>
<td>I<sup>2</sup>C</td>
<td><code>I2C1</code></td>
<td>connecteur 4 pin JST-SH</td>
</tr>
<tr>
<td rowspan="2">SPI</td>
<td><code>SPI1 CS0</code></td>
<td rowspan="2">connecteur 6 pin JST-SH</td>
</tr>
<tr>
<td><code>SPI1 CS1</code></td>
</tr>
<tr>
<td>CAN</td>
<td>TCAN1051 CAN</td>
<td>Connecteur 4 pin JST-SH</td>
</tr>
<tr>
<td>GPIO</td>
<td>---</td>
<td>8x connecteur 6 pin JST-SH</td>
</tr>
<tr>
<td>ADC</td>
<td>---</td>
<td>4x connecteur 6 pin JST-SH</td>
</tr>
<tr>
<td rowspan="2">Power output</td>
<td>3.3VDC</td>
<td rowspan="2">Connecteur 4 pin JST-SH</td>
</tr>
<tr>
<td>5VDC</td>
</tr>
<tr>
<td>Batterie</td>
<td>LiPo</td>
<td>Chargeur pour batterie LiPo de 2 cellules (2S)</td>
</tr>
<tr>
<td>Servo</td>
<td>Servo moteur driver</td>
<td>Régulateur 6VDC 4A</td>
</tr>
<tr>
<td>DEBUG</td>
<td>JTAG</td>
<td>Points de test</td>
</tr>
<tr>
<td>Source d'alimentation</td>
<td>---</td>
<td>
<ul>
<li>microUSB</li>
<li>Batterie LiPo (connecteur JST-XH)</li>
<li>Jack 9-18VDC</li>
</ul>
</td>
</tr>
<tr>
<td>Boutons programmables</td>
<td>---</td>
<td>
<ul>
<li>POWER</li>
<li>RESET</li>
<li>BOOT</li>
<li>MOD</li>
<li>PAU</li>
</ul>
</td>
</tr>
<tr>
<td>LED</td>
<td>---</td>
<td>
11 LED configurables
<ul>
<li>URS0-3</li>
<li>Rouge</li>
<li>Vert</li>
<li>WIFI</li>
<li>Batterie 0-3</li>
<li>Chargeur</li>
<li>Alimentation</li>
</ul>
</td>
</tr>
<tr>
<td rowspan="2">Controle moteur</td>
<td>Driver moteur DC</td>
<td>4x</td>
</tr>
<tr>
<td>Encodeur quadratique</td>
<td>4x</td>
</tr>
<tr>
<td rowspan="2">Capteurs</td>
<td>IMU</td>
<td>9 axes</td>
</tr>
<tr>
<td>Baromètre</td>
<td>---</td>
</tr>
</table>

# Préparation pour Ardupilot

## Téléchargement de Debian

Téléchargez la dernière image de `buster-console` depuis https://rcn-ee.net/rootfs/bb.org/testing/ ([bone-eMMC-flasher-debian-10.11-console-armhf-2022-02-03-1gb.img.xz](https://rcn-ee.net/rootfs/bb.org/testing/2022-02-03/buster-console/bone-eMMC-flasher-debian-10.11-console-armhf-2022-02-03-1gb.img.xz) utilisé dans cet exemple).

#### Note

Si l'image [bone-eMMC-flasher-debian-10.11-console-armhf-2022-02-03-1gb.img.xz](https://rcn-ee.net/rootfs/bb.org/testing/2022-02-03/buster-console/bone-eMMC-flasher-debian-10.11-console-armhf-2022-02-03-1gb.img.xz) est trop vieille ou plus disponible, sur https://rcn-ee.net/rootfs/bb.org/testing/ regarder le dossier le plus récent qui contient un sous-dossier `...-buster` et choisir l'image correspondante.

On peut également utiliser les images `...-iot` mais elle sont plus volumineuse et contiennent des services qui utilisent le CPU et la RAM inutilement.

Si le site n'est plus accessible, une version à été sauvergardé dans le dossier `images` du projet.

**⚠️ Attention, puisque le BBB possède une mémoire flash eMMC, il faut télécharger la version de `buster-console` à flasher sur une eMMC.**


> Ce tutoriel à été réaliser à partir d'une [version en anglais réalisée par Ardupilot](https://github.com/drtrigon/ardupilot_wiki/blob/master/common/source/docs/common-beagle-bone-blue.rst#connect-bbblue-to-a-ground-station-software).

## Flasher l'eMMC

Avant de flasher l'eMMC avec l'image, il faut flasher l'image sur une carte microSD (prévoir 4Go de mémoire pour être large). Je recommande l'outil [Balena Etcher](https://www.balena.io/etcher/) pour faire ça.

Lorsque c'est finit, placer la microSD dans le slot sur le BBB et alimenter la carte.

Les LED usr 0 à 3 devrait clignoter rapidement le temps du démarrage du programme de flash.

Lorsque le processus de flash sur l'eMMC démarre, les LED devrait afficher une animation comme une barre de chargement indetérminée (balyage de gauche à droite, puis inverse).

Lorsque le processus est terminé (prévoir entre 5 et 45min selon la vitesse  de la carte microSD), les 4 LED devraient être allumé, puis la carte s'éteindra automatiquement.

Lorsque le BBB s'est bien éteint (plus aucune LED allumée), il faut retirer la carte microSD sinon au prochain démarrage le processus de flash recommencera.

## Configurer internet

la carte BBB à la particularité de créer un réseau local (intervals d'ip 192.168.7.0/24 et 192.168.6.0/24) et de le partager via son port microUSB avec un PC qui y serait connecté.

> ⚠️ ce réseau ne fournit pas internet

Avec la carte branchée sur un PC, on va se connecter en SSH :
```bash
ssh debian@192.168.7.2
```

> Si cela ne fonctionne pas, tenter avec l'ip `192.168.6.2`

Le mot de passe par défaut est censé être `temppwd`, mais si ce n'est pas le cas il sera affiché dans le message de bienvenue du SSH.

Pour configurer une connexion wifi :
```console
debian@beaglebone:~$ connmanctl
connmanctl> enable wifi
Enabled wifi # il s'agit d'un message d'information
connmanctl> scan wifi
Scan completed for wifi # attendre que la console affiche que les wifi ont été scanné.
connmanctl> services
# devrait afficher la liste des wifi. Ex:
SSIDdeMonWifi     wifi_506583d4fc5e_544e434150413937414239_managed_psk
connmanctl> agent on
Agent registered
connmanctl> connect wifi_506583d4fc5e_544e434150413937414239_managed_psk
Passphrase? xxxxxxxxxxx
connected wifi_506583d4fc5e_544e434150413937414239_managed_psk # attendre le message de connexion
connmanctl> quit
```

Si tout s'est bien passé la LED verte au centre de la carte devrait être allumée.

Pour connaître l'addresse IP fournit par le wifi : `ip addr`

## Config SUDO

Pour simplifier la configuration de la carte et son utilisation, on va retirer la nécessité de donner le mot de passe du compte lorsqu'on souhaite utiliser `sudo` :
```bash
echo "debian ALL=(ALL) NOPASSWD: ALL" | sudo tee -a /etc/sudoers.d/debian >/dev/null
```

## Installation des packages nécessaires

Installer `locales` (sans quoi de nombreux programmes ne fonctionneront pas)
```console
sudo apt -y update
sudo apt install -y locales
sudo dpkg-reconfigure locales
```

> Si à la suite de apt update vous tomber sur l'erreur : `Release file is not yet valid`, il suffit de vérifier que la date sur la carte est bonne avec la commande `date` et de relancer la commande

Mettre à jour l'OS :
```console
sudo apt -y dist-upgrade
```

Installation des packages requis :
```console
sudo apt install -y git
sudo apt-get install -y cpufrequtils # devrait déjà être installé
```

## Configuration du CPU

Réglez le profil du CPU sur "Performance" :
```console
sudo sed -i 's/GOVERNOR="ondemand"/GOVERNOR="performance"/g' /etc/init.d/cpufrequtils
```

## Configuration du Kernel

Pour bien fonctionner, Ardupilot nécessite un kernel Real-Time (RT) au lieu d'un kernel regular.
On va configurer le kernel v5.10.x-ti + RT.

> Pour trouver la version la plus récente, regarder sur [elinux.org/Beagleboard](https://elinux.org/Beagleboard:BeagleBoneBlack_Debian#Kernel_Options), bien choisir un kernel qui comporte la mention `ti All BeagleBone Variants and BeagleBoard-X15 + RT` sinon Ardupilot pourrait ne pas fonctionner.

Il faut tout d'abord mettre à jour les scripts fournit par BeagleBoard : 
```console
cd /opt/scripts && git pull
```

Mettre à jour le kernel : 
```console
sudo /opt/scripts/tools/update_kernel.sh --ti-rt-channel --lts-5_10
```

Spécifier le device tree binary à utiliser au démarrage : 
```console
sudo sed -i 's/#dtb=/dtb=am335x-boneblue.dtb/g' /boot/uEnv.txt
```

Rédemarrer la carte et vérifier qu'on peut s'y connecter en SSH.

la carte devrait être prêtre à recevoir Ardupilot.

# Installation d'Ardupilot

## Création du service Ardurover

Créer un fichier de service vide pour que ardupilot démarre automatiquement au démarrage et fonctionne en arrière-plan :
```console
sudo nano /lib/systemd/system/ardurover.service
```

Y copier le contenu suivant : 
```
[Unit]
Description=ArduRover Service
After=networking.service
StartLimitIntervalSec=0
Conflicts=arducopter.service arduplane.service antennatracker.service

[Service]
ExecStart=/usr/bin/ardupilot/ardurover -C tcp:0.0.0.0:1243:wait
Restart=on-failure
RestartSec=1

[Install]
WantedBy=multi-user.target
```

Créer le dossier qui va accueillir le programme ardurover : 
```console
sudo mkdir -p /usr/bin/ardupilot
```

## Télécharger ArduRover

Télécharger le dernier executable de ArduRover pour la carte `blue` depuis firmware.ardupilot.org (ici on télécharge [Rover/stable-4.1.4/blue/ardurover](https://firmware.ardupilot.org/Rover/stable-4.1.4/blue/ardurover) et le copier dans le dossier `/usr/bin/ardupilot` : 
```console
sudo wget -O /usr/bin/ardupilot/ardurover https://firmware.ardupilot.org/Rover/stable-4.1.4/blue/ardurover
```

#### Note

Dans le cas où l'executable n'existerait plus sur les serveurs de ArduPilot, la version utilisée ici est disponible dans le dossier `images` du projet.

Mettre à jour les permissions du programme : 
```console
sudo chmod 0755 /usr/bin/ardupilot/a*
```

Et finalement autoriser le service ardurover à se lancer au démarrage : 
```console
sudo systemctl enable ardurover.service
```
