# Introduction
![image](https://user-images.githubusercontent.com/25278917/175260545-695d5691-abae-4182-99e7-0b59fd1d7f00.png)

Le MAX485 est un adaptateur entre le protocole électrique RS85 et TTL. Ce dernier est utilisé sur le projet pour la communication avec le moteur.

Vous trouverez sur cette page une documentation d'utilisation de cet adaptateur sur la beaglebone blue.

# Documentation

## Connexions du module
Le module dispose de deux headers à 4-pin sur le pcb. 

### Header 1 x 4 (côté données)

`RO` = Sortie du récepteur.  Se connecte à une broche série `RX` sur le microcontrôleur.

`RE` = Receiver Enable.  Actif = `LOW`.  Se connecte à une broche de sortie numérique sur un microcontrôleur. `LOW` pour activer le récepteur, `HIGH` pour activer l'émetteur.

`DE` = Émetteur Enable.  Actif = `HIGH`.  Typiquement jumelé à la broche RE.

`DI` = Entrée émetteur.  Se connecte à la broche série TX du microcontrôleur.

### Header 1 x 4 (côté sortie)

`VCC` = 5V

`B` = Ligne de données `B` inversée.

`A` = Ligne de données `A` non inversée.

`GND` = Terre

### Bornier à vis 1 x 2 (côté sortie)

`B` = Ligne inversée des données `B`. Se connecte à `B` sur le module distant

`A` = Ligne de données `A` non inversée.  Se connecte à `A` sur le module distant
