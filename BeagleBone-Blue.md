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
