# SAÉ 3.2 – Firmware épuré du robot Tumbller (groupe A)

Firmware d'origine ELEGOO (archive `Tumbller_Code_20191012`) épuré pas à pas. La régulation d'équilibre n'a pas été modifiée.

## Télécharger et ouvrir le code

1. Dans ce dossier GitHub, cliquer sur `Tumbller_epure_git.zip`, puis sur l'icône **Download raw file** (flèche vers le bas, en haut à droite du fichier).
2. Dans l'Explorateur Windows, faire un **clic droit sur le ZIP → Extraire tout… → Extraire**.
   ⚠️ Ne pas ouvrir le ZIP par double-clic pour lancer `Tumbller.ino` depuis l'archive : l'IDE ne verrait pas les autres fichiers et la compilation échouerait.
3. Ouvrir le dossier extrait et aller dans :
   `Tumbller_epure_git/Tumbller/`
   Ce dossier doit contenir `Tumbller.ino` **et** tous les fichiers `.h` / `.cpp` (MPU6050, KalmanFilter, MsTimer2, Pins, config, etc.).
4. Double-cliquer sur `Tumbller.ino` pour l'ouvrir dans l'Arduino IDE. Le dossier doit garder le nom `Tumbller`, sinon l'IDE propose de le déplacer.
5. Dans **Outils**, choisir la carte **Arduino Nano**, le processeur **ATmega328P** (ou **ATmega328P (Old Bootloader)** si le téléversement échoue), puis le bon port COM.
6. Téléverser, batterie éteinte.

> Astuce : si l'IDE affiche des erreurs de chemin, copier le dossier `Tumbller/` vers un chemin court sans accents ni espaces (ex. `C:\Arduino\Tumbller\`).

## Comportement attendu

- Allumer le robot en le tenant droit : il passe en équilibre après 1 à 2 s et les LED s'éteignent.
- Robot tombé (angle au-delà de ±22°) : moteurs coupés.
- Batterie entre 7,0 et 7,8 V, robot à l'arrêt : LED rouges clignotantes. Sous 7,0 V : moteurs coupés.
- Moniteur série à 9600 bauds : l'angle s'affiche toutes les 100 ms (option `AFFICHAGE_ANGLE_SERIE` dans `config.h`).

Ce qui ne marche plus, volontairement : commandes Bluetooth, bouton MODE, modes suivi et évitement, animations LED, relevage par la commande 4. Le robot tient l'équilibre sur place ; les déplacements reviendront au jalon 3 par l'ESP32.

## Historique (un commit par étape)

| Étape | Contenu | Flash (octets) | RAM (octets) |
| --- | --- | --- | --- |
| 0 | firmware d'origine | 22 508 | 1 371 |
| 0b | fins de ligne CRLF vers LF | 22 508 | 1 371 |
| 1 | code jamais utilisé | 22 492 | 1 359 |
| 2 | modes suivi et évitement | 19 692 | 1 340 |
| 3 | capteurs IR latéraux | 19 082 | 1 290 |
| 4 | animations LED | 16 500 | 765 |
| 5 | commandes Bluetooth et bouton | 15 408 | 757 |
| 6 | constantes nommées (`config.h`) | 15 408 | 757 |
| 7 | affichage série désactivable | 15 408 | 757 |
| 8 | commentaires en français | 15 408 | 757 |

Tailles obtenues avec avr-gcc 7.3 et le cœur Arduino AVR : l'Arduino IDE peut donner des valeurs légèrement différentes. Les étapes 6, 7 et 8 produisent exactement le même binaire que l'étape 5 (comparaison octet par octet).

## Si le robot ne marche pas

Revenir à une étape précédente pour trouver celle qui pose problème, par exemple :

```
git checkout <identifiant du commit de l'étape 4>
```

Téléverser, tester, puis revenir à la dernière version avec `git checkout main`.
