# PCB — Conception matérielle du VTX ESP32-C5

Ce dossier contient le projet **KiCad** complet (schéma et routage) et les fichiers de production envoyés chez **JLCPCB** (Gerbers, BOM, fichier de placement CPL).

## Sommaire

- [Cahier des charges](#cahier-des-charges)
- [Architecture matérielle](#architecture-matérielle)
- [Chaîne d'alimentation](#chaîne-dalimentation)
- [Module ESP32-C5-WROOM-1U](#module-esp32-c5-wroom-1u)
- [Caméra OV5640 (bus DVP)](#caméra-ov5640-bus-dvp)
- [Carte micro-SD](#carte-micro-sd)
- [USB-C](#usb-c)
- [Interfaces vers le contrôleur de vol](#interfaces-vers-le-contrôleur-de-vol)
- [Stack-up réel et règles de routage](#stack-up-réel-et-règles-de-routage)
- [Paire différentielle USB : impédance et routage](#paire-différentielle-usb--impédance-et-routage)
- [Placement et intégrité du signal](#placement-et-intégrité-du-signal)
- [Schématique, routage et 3D](#schématique-routage-et-3d)
- [Fabrication](#fabrication)

## Cahier des charges

- Capturer la vidéo d'une **OV5640** et la diffuser en **WiFi 5 GHz**, avec enregistrement possible sur **carte micro-SD**.
- Être alimenté soit par l'**USB-C** (programmation et essais sur l'établi), soit par le **5 V du contrôleur de vol** une fois monté sur le drone.
- Dialoguer avec le contrôleur de vol en **UART**, pour l'OSD (affichage des infos de vol) via MSP DisplayPort.
- Rester bas coût : environ 40 € de composants, **assemblage une seule face** chez JLCPCB.

| Caractéristique | Valeur |
| :--- | :--- |
| Dimensions | 43 × 51,1 mm, 3 trous de fixation M2 |
| PCB | 4 couches, 1,6 mm, tous les composants sur la face top |
| SoC | ESP32-C5 (RISC-V, WiFi 6 2,4 / 5 GHz) en module **WROOM-1U-N8R8** (8 Mo flash + 8 Mo PSRAM, connecteur d'antenne U.FL) |
| Caméra | OV5640 sur connecteur FPC 24 broches, bus DVP 8 bits |
| Stockage | micro-SD en mode SPI |
| Alimentation | USB-C ou pad 5 V → OR'ing Schottky → LDO 3,3 V 1 A → LDO 2,8 V et 1,5 V pour la caméra |
| Routage | 556 segments, 143 vias, dont 72 vias de masse |

## Architecture matérielle

```mermaid
flowchart LR
    USB["USB-C<br/>VBUS 5 V"] --> D2["Schottky SS34"]
    ESC["Pad +5V_ESC<br/>(depuis le FC)"] --> D3["Schottky SS34"]
    D2 --> VIN(("Vin"))
    D3 --> VIN
    VIN --> LDO33["LDO TLV76733<br/>3,3 V / 1 A"]
    LDO33 --> ESP["ESP32-C5-WROOM-1U"]
    LDO33 --> SD["micro-SD"]
    LDO33 --> LDO28["LDO XC6206<br/>2,8 V (AVDD/DOVDD)"]
    LDO33 --> LDO15["LDO XC6206<br/>1,5 V (DVDD)"]
    LDO28 --> CAM["OV5640"]
    LDO15 --> CAM
    CAM -- "DVP 8 bits + PCLK" --> ESP
    ESP -- "XCLK 24 MHz via buffer 2,8 V" --> CAM
    ESP -- "SPI" --> SD
    USB -- "USB FS (D+/D−)" --> ESP
    ESP -- "UART" --> FC["Contrôleur de vol"]
    ESP -- "U.FL" --> ANT["Antenne Lollipop<br/>5,8 GHz RHCP"]
```

## Chaîne d'alimentation

### Deux sources, un OR'ing

Le VTX peut être alimenté par l'**USB-C** (VBUS) ou par le **pad +5V_ESC** venant du contrôleur de vol. Deux diodes Schottky **SS34** (40 V, 3 A) font un « OU » des deux sources sur le rail **Vin**. Les deux peuvent être branchées en même temps sans que l'une ne réalimente l'autre, ce qui protège notamment le port USB du PC.

Contrepartie : la chute de tension de la Schottky, quelques centaines de mV. Vin est un peu sous 5 V, ce qui reste largement suffisant pour un LDO 3,3 V.

### Régulation

| Rail | Régulateur | Charges | Découplage |
| :--- | :--- | :--- | :--- |
| `+3.3V` | **TLV76733** (TI, LDO 1 A, WSON-6 2 × 2 mm) | Module ESP32-C5, micro-SD, LED | 22 µF + 10 µF + 4,7 µF + 2 × 1 µF + 3 × 100 nF |
| `AVDD` (2,8 V) | **XC6206-2.8V** | Partie analogique et E/S de la caméra (AVDD, DOVDD), buffer XCLK, pull-ups I2C | 3 × 1 µF + 2 × 100 nF |
| `DVDD` (1,5 V) | **XC6206P152** | Cœur numérique de la caméra | 2 × 1 µF + 100 nF |

- **Pourquoi des LDO et pas un buck ?** Le système consomme environ 0,3 A sous 5 V (voir [performances](../performances_and_prices/README.md)). La perte du LDO 3,3 V vaut environ (Vin − 3,3 V) × I, soit quelques centaines de mW, ce qui reste acceptable. Un LDO n'ajoute surtout **aucun bruit de découpage** à côté d'un émetteur WiFi et d'un capteur d'image. L'empreinte du TLV76733 intègre des **vias thermiques** sous son pad exposé.
- **Trois rails pour la caméra** : l'OV5640 demande 2,8 V pour l'analogique et les E/S, et 1,5 V pour son cœur numérique. Les deux sont créés à partir du 3,3 V par de petits LDO dédiés, placés au plus près du connecteur caméra.
- Une **LED** témoin sur le 3,3 V (via 1 kΩ).

## Module ESP32-C5-WROOM-1U

- **Choix d'un module plutôt que la puce nue** : le module intègre le quartz, la flash, la PSRAM, l'adaptation RF et le blindage. La partie la plus critique, la RF 5 GHz, est donc déjà conçue et certifiée.
- **Version « 1U »** : l'antenne n'est pas imprimée sur le module, elle se branche sur un **connecteur U.FL**. Il n'y a donc **aucune piste RF 50 Ω** à router sur mon PCB : la liaison 50 Ω est assurée par le module et par le câble coaxial de l'antenne. Ça me permet aussi de déporter une antenne **Lollipop RHCP** (polarisation circulaire droite), bien plus adaptée à un drone qu'une antenne imprimée.
- **Démarrage** :
  - **EN** : pull-up de 10 kΩ (R20), condensateur de 100 nF (C4) et bouton **RESET** (SW1, à travers R5 = 100 Ω). Le réseau RC retarde le démarrage du module le temps que l'alimentation se stabilise.
  - **IO_BOOT** : pull-up de 10 kΩ (R19), 100 nF (C3) et bouton **BOOT** (SW2) pour forcer le mode téléchargement.
- **Découplage** au pied du module : 22 µF + 100 nF (C100, C99) au plus près de la broche 3,3 V.

## Caméra OV5640 (bus DVP)

La caméra se branche sur un connecteur **FPC 24 broches**. Le bus parallèle DVP est le signal le plus délicat de la carte : 8 lignes de données échantillonnées sur chaque front de l'horloge pixel PCLK.

- **Bus 8 bits** : l'OV5640 sort 10 bits (D0 à D9). En mode 8 bits, on utilise les **8 bits de poids fort D2 à D9**. D0 et D1 restent non connectés.
- **Résistances série de 22 Ω** sur les 8 lignes de données, sur PCLK et sur XCLK (R8 à R18, R22, R9), placées côté source. C'est une **terminaison série** : la résistance, ajoutée à l'impédance de sortie du driver, se rapproche de l'impédance de la piste. Elle amortit les rebonds et limite le *ringing* sur des fronts rapides. Elle réduit aussi les courants d'appel et donc le rayonnement.
- **Horloge XCLK (24 MHz)** : générée par l'ESP32-C5 en 3,3 V, elle passe par un buffer **SN74LVC1G34** alimenté en 2,8 V. Ce buffer sert de **translateur de niveau** vers les E/S 2,8 V de la caméra.
- **SCCB / I2C** (configuration du capteur) : pull-ups de 4,7 kΩ vers le 2,8 V (R13, R14).
- **PWDN** tiré à la masse (R21, 10 kΩ) et **RESET** tiré à l'AVDD (R26, 10 kΩ) avec 100 nF (C15) : la caméra est toujours active et sort proprement de reset à la mise sous tension, sans GPIO dédié.
- **VSYNC et HREF ne sont pas câblés**, faute de GPIO et parce que le périphérique PARLIO de l'ESP32-C5 ne sait pas exploiter VSYNC. Le découpage des images se fait en logiciel sur les marqueurs JPEG. Voir [code](../code/README.md#pourquoi-vsynchref-ne-sont-pas-câblés-et-comment-on-sen-passe).

## Carte micro-SD

- Lecteur **TF-115** en **mode SPI** : CLK, CMD (MOSI), DAT0 (MISO) et DAT3 (CS).
- **22 Ω série** sur CLK, CMD et DAT0 (R31, R30, R32) pour amortir les fronts.
- **Pull-ups de 10 kΩ** sur CMD, DAT0 et DAT3/CS (R28, R29, R27), comme le demande la norme SD au démarrage.

## USB-C

- Connecteur **USB-C 16 broches** en USB 2.0, relié à l'**USB Serial/JTAG** intégré de l'ESP32-C5 (Full-Speed, 12 Mbit/s). Il sert à la programmation, aux logs série et au débogage, sans convertisseur USB-UART externe.
- **CC1 / CC2** à la masse par **5,1 kΩ** (R1, R2) : la carte se déclare comme *sink* et reçoit le 5 V d'un chargeur ou d'un câble C-vers-C.
- **Protection ESD** : **USBLC6-2P6** (U2) sur D+ / D−, et **ESD5341N** (D1) sur VBUS.
- Découplage de VBUS : 4,7 µF + 100 nF (C19, C9).

## Interfaces vers le contrôleur de vol

| Pad | Signaux | Usage |
| :--- | :--- | :--- |
| J4 | +5V_ESC, GND | Alimentation depuis le contrôleur de vol |
| J3 | TXD, RXD | UART vers le contrôleur de vol (OSD MSP DisplayPort) |

## Stack-up réel et règles de routage

Stack-up JLCPCB 4 couches, 1,6 mm :

| Couche | Rôle **réel** dans le fichier KiCad | Épaisseur |
| :--- | :--- | :--- |
| **L1 — F.Cu** | Composants, signaux, remplissage GND, îlots +3.3V | 35 µm |
| *Prepreg* | FR4, εr = 4,5 | 0,1 mm |
| **L2 — In1.Cu** | **Plan +3.3V** (≈ 83 % de la surface), traversé par les pistes AVDD et DVDD | 35 µm |
| *Core* | FR4 | 1,24 mm |
| **L3 — In2.Cu** | **Plan de masse** (≈ 86 % de la surface) | 35 µm |
| *Prepreg* | FR4, εr = 4,5 | 0,1 mm |
| **L4 — B.Cu** | Signaux (caméra, SD, UART, USB) + remplissage GND | 35 µm |

> **Correction par rapport à la première version de ce README** : le stack-up n'est pas SIGNAL / GND / GND / SIGNAL, mais **SIGNAL / 3,3 V / GND / SIGNAL**. Les signaux de L1 prennent donc le **plan 3,3 V** comme référence, et ceux de L4 le **plan de masse**. Un plan d'alimentation bien découplé sert aussi de référence pour les signaux, mais il faut en tenir compte aux changements de couche (voir ci-dessous).

Règles utilisées (classe *Default*, aucune classe dédiée) :

| Règle | Valeur |
| :--- | :--- |
| Piste par défaut | 0,2 mm |
| Pistes d'alimentation | 0,3 à 0,6 mm |
| UART vers le FC | 0,4 mm |
| Isolement | 0,2 mm |
| Vias | Ø 0,7 / perçage 0,3 mm (130) et Ø 0,6 / 0,3 mm (13) |
| Paire différentielle | 0,2 mm / écart 0,25 mm (**valeurs par défaut de KiCad**) |

## Paire différentielle USB : impédance et routage

### Ce que demande la norme

L'USB 2.0, que l'ESP32-C5 implémente en Full-Speed comme le STM32 du contrôleur de vol, impose sur le circuit imprimé :
- une **impédance différentielle de 90 Ω ± 15 %**, soit entre **76,5 et 103,5 Ω** ;
- une impédance de **45 Ω ± 15 %** pour chaque ligne prise seule (impédance de mode commun).

Ces valeurs reprennent l'impédance du câble USB : la piste doit la prolonger sans rupture pour éviter les réflexions.

### Ce qui a été fait réellement

**Je n'ai pas calculé l'impédance de la paire en concevant la carte.** La paire a été routée avec les **valeurs par défaut de KiCad** (0,2 mm de large, 0,25 mm d'écart), sans classe de net dédiée, sans calcul et sans impédance contrôlée commandée chez JLCPCB.

J'ai recalculé après coup l'impédance réelle de cette géométrie sur le stack-up de la carte (prepreg 0,1 mm, εr = 4,5, cuivre 35 µm), avec un solveur 2D par différences finies (équation de Laplace sur la section de la ligne). Les valeurs sont cohérentes avec le calculateur de lignes de KiCad, en mode *Coupled Microstrip Line* :

| Grandeur | Requis | VTX (W = 0,2 mm, S = 0,25 mm) |
| :--- | :--- | :--- |
| Impédance différentielle Z<sub>diff</sub> | 90 Ω ± 15 % | **≈ 86 Ω** |
| Impédance d'une ligne seule Z<sub>0</sub> | 45 Ω ± 15 % | ≈ 46 Ω |

Le résultat tombe **dans la tolérance, mais par chance** : ces valeurs par défaut se trouvent donner presque 90 Ω sur ce stack-up précis. Avec un prepreg de 0,2 mm (stack-up JLCPCB « 7628 »), la même géométrie donnerait environ 115 Ω, hors tolérance. Le vernis épargne, non modélisé ici, abaisse encore l'impédance de quelques ohms.

Plusieurs règles de routage ne sont pas respectées non plus :

| Règle | Bonne pratique | Sur la carte |
| :--- | :--- | :--- |
| Écart constant | Couplage serré et régulier sur toute la longueur | Écart de 0,25 mm sur la partie en B.Cu (≈ 17 mm), mais la paire **s'écarte jusqu'à 1 mm** côté F.Cu, autour de la protection ESD et du module |
| Changements de couche | Les éviter, ou poser un **via de masse** contre chaque via de signal | **2 changements de couche par ligne** (F.Cu → B.Cu → F.Cu), le via de masse le plus proche étant à **2,7 à 4 mm** |
| Plan de référence continu | Un seul plan de référence, idéalement la masse | En L1, la paire est référencée au **plan 3,3 V**, en L4 au **plan de masse**. Au changement de couche, le courant de retour doit passer d'un plan à l'autre à travers les condensateurs de découplage |
| Appariement des longueurs | Écart de longueur minimal | D+ ≈ 37,0 mm, D− ≈ 35,6 mm, soit **1,4 mm d'écart** |

### Pourquoi ça fonctionne quand même

Ce n'est pas tout à fait de la magie : en **Full-Speed (12 Mbit/s)**, les fronts du signal USB durent **4 à 20 ns**. La paire mesure environ 37 mm, ce qui représente un temps de propagation d'environ **0,2 ns** (vitesse de l'ordre de 0,59 c). La ligne est donc **électriquement courte** : la règle usuelle place la longueur critique vers 1/6 du temps de montée, soit plus de 10 cm ici. Les réflexions dues aux ruptures d'impédance s'éteignent bien avant la fin du front et ne déforment pas le signal.

**En USB High-Speed (480 Mbit/s, fronts d'environ 0,5 ns), le même routage ne serait pas acceptable** : la longueur critique tomberait à environ 1,5 cm, et chaque rupture deviendrait visible sur le diagramme de l'œil.

### Comment je le corrigerais (révision 2)

| Géométrie sur ce stack-up (H = 0,1 mm, εr = 4,5) | Z<sub>diff</sub> calculée |
| :--- | :--- |
| W = 0,20 mm, S = 0,25 mm (actuel) | ≈ 86 Ω |
| **W = 0,16 mm, S = 0,15 mm** | **≈ 91 Ω** |
| W = 0,18 mm, S = 0,25 mm | ≈ 91 Ω |

1. Créer une **classe de net `USB_90R`** dans KiCad avec la géométrie calculée, et router D+ / D− avec le **routeur de paires différentielles**.
2. Vérifier la géométrie avec le **calculateur d'impédance de JLCPCB** sur le stack-up exact commandé, et commander l'**impédance contrôlée**.
3. Router toute la paire **sur une seule couche**, au-dessus du **plan de masse**. Sinon, poser un **via de masse contre chaque via de signal**.
4. Garder un **écart constant** jusqu'aux pastilles, et apparier les longueurs.

## Placement et intégrité du signal

- **Tous les composants en face top** : l'assemblage une seule face chez JLCPCB est nettement moins cher.
- **Le module en haut à droite**, avec son connecteur U.FL accessible. **Le connecteur caméra juste en dessous**, entouré de ses LDO 2,8 V / 1,5 V et du buffer XCLK. **La micro-SD en haut à gauche**, l'**USB-C et l'alimentation en bas à gauche**, les **pads vers le FC** sur le bord inférieur.
- **Terminaisons série** : les 22 Ω de la caméra sont regroupés en ligne entre le module et le connecteur FPC, à environ 5 mm de ce dernier. Une terminaison série est la plus efficace au plus près de l'émetteur, ici la caméra pour les données et PCLK : c'est un point à resserrer en révision 2.
- **Stitching de masse** : 72 vias de masse relient le remplissage GND des faces externes au plan de masse L3, pour offrir aux courants de retour un chemin court.
- **Alimentations caméra séparées** : AVDD et DVDD sont générés localement, filtrés par leurs propres condensateurs, et routés en interne sur L2.

## Schématique, routage et 3D

Voici la schématique :
<p align="center">
<img width="1000" src="../media/schematiqueVTX.png" alt="Schématique" />
</p>

Le routage, face top puis face bottom :
<p align="center">
<img width="900" src="../media/top.png" alt="top" />
</p>
<p align="center">
<img width="900" src="../media/bot.png" alt="bot" />
</p>

Vues de fabrication, générées à partir des Gerbers envoyés à JLCPCB :
<p align="center">
<img width="420" src="../media/pcb/pcb_top.png" alt="PCB face top" />
<img width="420" src="../media/pcb/pcb_bottom.png" alt="PCB face bottom" />
</p>

Les 4 couches de cuivre, vues de dessus par transparence : L1 (signaux), L2 (plan 3,3 V traversé par AVDD et DVDD), L3 (masse), L4 (signaux) :
<p align="center">
<img width="215" src="../media/pcb/couche_L1_F.Cu.png" alt="L1" />
<img width="215" src="../media/pcb/couche_L2_In1.Cu.png" alt="L2" />
<img width="215" src="../media/pcb/couche_L3_In2.Cu.png" alt="L3" />
<img width="215" src="../media/pcb/couche_L4_B.Cu.png" alt="L4" />
</p>

La 3D :
<p align="center">
<img width="900" src="../media/3D.png" alt="3D" />
</p>

## Fabrication

- **JLCPCB** : PCB 4 couches 1,6 mm et assemblage de la face top (PCBA).
- Fichiers de ce dossier :
  - [`GERBER-Projet_Drone_C5_VTX.zip`](GERBER-Projet_Drone_C5_VTX.zip) : Gerbers et perçages ;
  - [`BOM-Projet_Drone_C5_VTX.csv`](BOM-Projet_Drone_C5_VTX.csv) : nomenclature avec références LCSC ;
  - [`CPL-Projet_Drone_C5_VTX.csv`](CPL-Projet_Drone_C5_VTX.csv) : positions des composants ;
  - [`Projet_Drone_C5_VTX.kicad_pro`](Projet_Drone_C5_VTX.kicad_pro), [`.kicad_sch`](Projet_Drone_C5_VTX.kicad_sch), [`.kicad_pcb`](Projet_Drone_C5_VTX.kicad_pcb) : projet KiCad.
