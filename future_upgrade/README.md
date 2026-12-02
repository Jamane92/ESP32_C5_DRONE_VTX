Pour pénétrer des environnements denses (bâtiments, forêts), l'amélioration envisagée est matérielle : ajouter un **amplificateur de signal (LNA/PA)** entre l'ESP32 et l'antenne Lollipop.

L'impact de l'augmentation des Watts : Augmenter la puissance TX (par exemple passer de 50 mW à 1 Watt) n'empêche pas le signal d'être bloqué par un obstacle, mais lui donne une "force de frappe" bien supérieure. Si un mur atténue le signal de 15 dB, un signal partant à +30 dBm (1 Watt) traversera le mur en conservant +15 dBm de l'autre côté (+30 dBm − 15 dB), permettant à la puce RTL8812Au de continuer à recevoir le flux vidéo sans coupure.


Voici un exemple d'amplificateur avec un gain de 20 dB, de 28mm x 23mm :

<p align="center">
<img width="1000" src="../media/ampli.png" alt="Schématique" />
</p>

## Révision 2 du PCB

Les points relevés en relisant la carte (détails dans [PCB](../PCB/README.md)) :

1. **Paire USB à 90 Ω calculée** : classe de net dédiée (W = 0,16 mm / S = 0,15 mm sur ce stack-up, à confirmer avec le calculateur JLCPCB), routage sur une seule couche au-dessus de la masse, écart constant jusqu'aux pastilles, longueurs appariées.
2. **Stack-up** : mettre le **plan de masse en L2**, directement sous la couche des composants, et descendre le 3,3 V en L3. Tous les signaux de L1 seraient alors référencés à la masse.
3. **Vias de masse** systématiques à côté de chaque via de signal rapide (USB, PCLK, XCLK), pour que le courant de retour change de couche avec le signal.
4. **Terminaisons série** de la caméra au plus près du connecteur FPC, puisque c'est la caméra qui émet les données et PCLK.
5. **Réseau RC sur EN** (10 kΩ / 100 nF, soit 1 ms) : vérifier la constante de temps face aux recommandations du guide matériel Espressif pour l'ESP32-C5.

