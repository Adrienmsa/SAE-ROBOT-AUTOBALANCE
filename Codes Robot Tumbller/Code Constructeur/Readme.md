# SAÉ 3.2 – Firmware d'origine du robot Tumbller (ELEGOO)

Code constructeur d'origine du robot auto-équilibré ELEGOO Tumbller (archive `Tumbller_Code_20191012`), conservé sans modification. Il sert de **référence** pour la version épurée du groupe A (voir le dossier `Codes épurés`).

## Matériel ciblé

- Carte : Arduino Nano (ATmega328P)
- Centrale inertielle : MPU6050 (accéléromètre + gyroscope, liaison I2C)
- Moteurs à courant continu avec encodeurs, pilotés par un driver de moteurs
- Capteur à ultrasons (avant) et capteurs infrarouges latéraux
- LED RGB adressables
- Module Bluetooth (liaison série)
- Batterie Li-ion 2S (environ 7,4 V)

## Télécharger et ouvrir le code

1. Dans ce dossier GitHub, cliquer sur le fichier `.zip`, puis sur l'icône **Download raw file** (flèche vers le bas, en haut à droite du fichier).
2. Dans l'Explorateur Windows, faire un **clic droit sur le ZIP → Extraire tout… → Extraire**.
   ⚠️ Ne pas ouvrir le ZIP par double-clic pour lancer `Tumbller.ino` depuis l'archive : l'IDE ne verrait pas les autres fichiers et la compilation échouerait.
3. Ouvrir le dossier extrait et aller dans le dossier `Tumbller/`. Il doit contenir `Tumbller.ino` **et** tous les fichiers `.h` / `.cpp`.
4. Double-cliquer sur `Tumbller.ino` pour l'ouvrir dans l'Arduino IDE. Le dossier doit garder le nom `Tumbller`.
5. Sur la carte d'interface du robot, placer le cavalier sur la position **DOWNLOAD** (le module Bluetooth partage la liaison série avec l'USB).
6. Dans **Outils**, choisir la carte **Arduino Nano**, le processeur **ATmega328P** (ou **ATmega328P (Old Bootloader)** si le téléversement échoue), puis le bon port COM.
7. Téléverser, batterie éteinte.
8. Remettre le cavalier sur la position **BLUETOOTH** pour pouvoir piloter le robot depuis l'application.

> Astuce : si l'IDE affiche des erreurs de chemin, copier le dossier `Tumbller/` vers un chemin court sans accents ni espaces (ex. `C:\Arduino\Tumbller\`).

## Fonctions du firmware d'origine

### Équilibre (fonction principale)

- Lecture du MPU6050 et estimation de l'angle d'inclinaison par un **filtre de Kalman**.
- Interruption périodique de **5 ms** (bibliothèque MsTimer2) qui exécute la régulation.
- **Boucle d'angle** de type PD : elle maintient le robot vertical.
- **Boucle de vitesse** de type PI, calculée environ toutes les 40 ms à partir des encodeurs : elle empêche le robot de dériver.
- **Boucle de rotation** : elle gère les virages commandés.
- Coupure des moteurs si le robot est tombé (angle trop important).

### Modes de fonctionnement

- **Veille** : le robot tient l'équilibre sur place.
- **Suivi** : le robot suit un objet placé devant lui grâce au capteur à ultrasons.
- **Évitement d'obstacles** : le robot avance et contourne les obstacles grâce au capteur à ultrasons et aux capteurs IR latéraux.
- **Pilotage Bluetooth** : avancer, reculer, tourner et changer de mode depuis l'application ELEGOO.

### Autres fonctions

- **Bouton MODE** : il fait défiler les modes sans téléphone.
- **Animations LED RGB** : la couleur ou l'effet change selon le mode actif.
- **Surveillance de la batterie** : la tension est mesurée et une alerte s'affiche quand elle est faible.

## Commandes Bluetooth

Le robot reçoit des caractères envoyés par l'application ELEGOO, qui sont traités dans le `switch` de `Tumbller.ino`.

⚠️ L'affectation exacte des caractères change selon les versions du firmware et de la notice. Pour cette version, la référence reste le `switch` de réception série dans `Tumbller.ino`.

## Rôle des fichiers

| Fichier | Rôle |
| --- | --- |
| `Tumbller.ino` | Programme principal : initialisation, boucle, réception des commandes, gestion des modes |
| `BalanceCar.h` | Régulation d'équilibre (angle, vitesse, rotation) et commande des moteurs |
| `KalmanFilter.cpp/.h` | Fusion accéléromètre/gyroscope pour estimer l'angle |
| `MPU6050.cpp/.h`, `I2Cdev.cpp/.h` | Pilote du capteur MPU6050 et communication I2C |
| `MsTimer2.cpp/.h` | Interruption périodique (5 ms) pour la régulation |
| `PinChangeInt.h` | Interruptions sur broches pour compter les impulsions des encodeurs |
| `Pins.h` | Affectation des broches |
| `mode.h` | Définition des modes de fonctionnement |
| `Ultrasonic.h` | Mesure de distance (suivi et évitement) |
| `Rgb.h`, `Adafruit_NeoPixel.cpp/.h` | Gestion des LED RGB |
| `voltage.h` | Mesure de la tension batterie |

## Lien avec la version épurée

La version épurée du groupe A garde uniquement la fonction d'équilibre. Elle supprime les modes suivi et évitement, les capteurs IR, les animations LED, les commandes Bluetooth et le bouton MODE. Le détail étape par étape est donné dans le README du dossier `Codes épurés`.
