# Comment installer le Firmware ON6DP sur un M5Stack Core : guide pour les débutants

Depuis un certain temps, je disposais de module M5 Stack et je me suis dis que ce serait bien de les utiliser pour essayer de faire un firmware MESHCORE. J'y suis arrivé avec l'aide de Claude. J'ai décidé de faire un guide pour le radioamateur novice qui possède des modules M5 Stack ou qui en a déjà

Ce guide s'adresse à un radioamateur qui n'a jamais compilé de firmware.

En suivant, étape par étape , tu devrais y arriver. Il faut compter environ une heure, dont une bonne partie d'attente pendant les téléchargements.

## À quoi sert le firmware?

Le **Firmware ON6DP v1.0** transforme un M5Stack Core en **repeater MeshCore**, avec Wifi et serverMQTT. Il reçoit les messages du réseau maillé LoRa et les retransmet pour étendre la couverture. Le firmware est construit sur MeshCore 1.18.0 et ajoute ce que le M5Stack permet de faire en plus :

- **Un écran couleur** avec quatre pages : état, radio, réseau, voisins.

- **Trois boutons** pour changer de page, envoyer une annonce (advert) et régler l'écran.

- **Une passerelle MQTT** : chaque paquet entendu est envoyé à un serveur par le câble réseau ou par le WiFi, ce qui permet de suivre le réseau sur une carte comme CoreScope.

- **Un mode configuration** : le WiFi peut se règler depuis un téléphone, sans ordinateur. ou depuis votre réseau wifi local

- **Un avis de mise à jour** à l'écran quand une nouvelle version est publiée.

Le M5Stack n'est pas un appareil de messagerie dans cette configuration : pour écrire des messages, il faut un second appareil MeshCore (un « companion ») relié à un smartphone.

## Quel matériel est nécessaire?

| Élément                                                                                     | Rôle                                                | Indispensable ?                                 |
|---------------------------------------------------------------------------------------------|-----------------------------------------------------|-------------------------------------------------|
| **M5Stack Core Basic** (le modèle à 3 boutons ; les modèles Gray et Fire conviennent aussi) | Le cerveau : processeur ESP32, écran, boutons, WiFi | Oui                                             |
| **Module13.2 LoRa-1262**, version 868 MHz                                                   | La radio LoRa (puce SX1262)                         | Oui                                             |
| **Antenne 868 MHz** (livrée avec le module LoRa)                                            | Émission et réception                               | Oui                                             |
| **LAN Module 13.2** (puce W5500)                                                            | La prise réseau RJ45 pour la passerelle par câble   | Non : sans lui, la passerelle passe par le WiFi |
| **Câble USB-C** qui transporte les données                                                  | Alimentation et envoi du firmware                   | Oui                                             |
| **PC sous Windows 10 ou 11**                                                                | Compilation du firmware                             | Oui                                             |

**ATTENTION:** Les modèles Core2 et CoreS3 (écran tactile, sans boutons) ne sont pas pris en charge par ce firmware.

Un câble USB-C prévu uniquement pour la charge ne permet pas d'envoyer le firmware. En cas de doute, prends celui qui était dans la boîte du Core si tu dois commander un module Core

> **Visse toujours l'antenne avant de mettre sous tension.** Émettre sans antenne peut endommager le module radio.

## Étape 1 : Régler le module LoRa et empiler les modules

Le module LoRa (Module 13.2 Lora-1262) dispose d'une rangée de 11 petits interrupteurs (DIP switches). Ils décident par quelles broches du Core la radio est commandée. À la livraison, ils sont tous sur OFF : la radio n'est reliée à rien et le firmware reste bloqué sur « Please wait ».

**Mets sur ON les interrupteurs 4, 6 et 10. Laisse tous les autres sur OFF.** Une pointe de stylo ou un petit tournevis suffit.

| Interrupteur | Signal | Broche du Core |
|--------------|--------|----------------|
| 4            | NSS    | G15            |
| 6            | BUSY   | G36            |
| 10           | IRQ    | G34            |

<img src="guide-debutant/module-lora-dessus.jpg" width="420" alt="Le module LoRa vu de dessus : la rangée d'interrupteurs est au centre de la carte" />

*Le module LoRa vu de dessus. Les interrupteurs sont au centre de la carte, numérotés de 1 à 11.*

<img src="guide-debutant/module-lora-tableau.jpg" width="420" alt="Le dos du module LoRa : tableau imprimé des broches par interrupteur" />

*Au dos du module, un tableau rappelle la broche commandée par chaque interrupteur. La colonne « Core » est celle qui nous concerne.*

Le module LoRa a aussi un petit bloc de deux interrupteurs marqués A et B : laisse-les tous les deux sur 0.

**Le module LAN ,qui s'emboite aussi, ne demande aucun réglage** : il s'utilise tel qu'il sort de la boîte.

Ensuite :

1.  Retire le socle d'origine du Core (il se déboîte en tirant).

2.  Emboîte le module LoRa puis le module LAN sous le Core (module principal, celui avec l'écran), en alignant le grand connecteur. L'ordre des deux modules n'a pas d'importance.

3.  Visse l'antenne sur le module LoRa.

## Étape 2 : installer les programmes sur ton PC Windows

Trois programmes gratuits sont nécessaires. Installe-les dans cet ordre, en gardant les choix proposés par défaut.

| Programme              | À quoi il sert                                                      | Où le trouver                                                                                                             |
|------------------------|---------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| **Git for Windows**    | Télécharger le firmware depuis GitHub et récupérer les mises à jour | [git-scm.com](https://git-scm.com)                                                                                        |
| **Visual Studio Code** | L'éditeur dans lequel on ouvre le projet                            | [code.visualstudio.com](https://code.visualstudio.com)                                                                    |
| **PlatformIO IDE**     | L'outil qui compile le firmware et l'envoie dans le M5              | Dans Visual Studio Code : icône Extensions (les quatre carrés à gauche), cherche « PlatformIO IDE », clique sur Installer |

Après l'installation de PlatformIO, attends la fin de sa mise en place (un message en bas à droite l'indique), puis ferme et rouvre Visual Studio Code.

**Le pilote USB.** Branche le Core au PC Windows avec le câble USB-C. Windows 10 et 11 reconnaissent en général la puce USB du Core tout seuls. Pour le vérifier, ouvre le Gestionnaire de périphériques, rubrique « Ports (COM et LPT) » : une ligne doit apparaître quand tu branches le Module Core (module principal) , par exemple « USB-Enhanced-SERIAL CH9102 (COM11) ». **Note ce numéro de port COM**, il servira plus loin. Chez toi ce sera peut etre un autre numéro de port COM mais note le alors.

Si rien n'apparaît, installe le pilote CH9102 proposé sur la page de téléchargement du site de M5Stack.

## Étape 3 : Télécharger le firmware

Ouvre **PowerShell** de préférence en administrateur (menu Démarrer, tape « PowerShell ») et copie ces deux lignes :

```powershell
cd $env:USERPROFILE
git clone https://github.com/on6dp/M5-Stack-Meshcore-Firmware.git
```

Un dossier M5-Stack-Meshcore-Firmware est créé dans ton dossier personnel (C:\Users\tonNom). Il contient tout le code.

Plus tard, pour récupérer une nouvelle version :

```powershell
cd $env:USERPROFILE\M5-Stack-Meshcore-Firmware
git stash
git pull
git stash pop
```

git stash met tes réglages personnels de côté, git pull télécharge la nouvelle version, git stash pop remet tes réglages.

## Étape 4 : Personnaliser ton repeater (=customized)

Dans Visual Studio Code, menu Fichier > Ouvrir le dossier, choisis M5-Stack-Meshcore-Firmware. Ouvre ensuite le fichier :

`variants/m5stack_core/platformio.ini`

Attention, il existe un autre platformio.ini à la racine du dossier : ce n'est pas celui-là !!

Cherche la section `[env:M5Stack_Core_repeater_lan_mqtt]` et adapte ces lignes :

| Ligne                                | Ce qu'il faut y mettre                                              |
|--------------------------------------|---------------------------------------------------------------------|
| -D ADVERT_NAME='"ON6DP M5 Repeater"' | Le nom de ton repeater, avec ton indicatif                          |
| -D ADVERT_LAT= et -D ADVERT_LON=     | La latitude et la longitude de ton installation, en degrés décimaux |
| -D ADMIN_PASSWORD='"..."'            | Un mot de passe d'administration que tu choisis                     |
| -D MQTT_SERVER='"mqtt.no-ip.org"'    | L'adresse du serveur MQTT qui reçoit les paquets                    |
| -D MQTT_TOPIC= et -D MQTT_CLIENT_ID= | Remplace m5core_repeater par un nom propre à ton appareil           |

Respecte exactement la ponctuation : une apostrophe, un guillemet, le texte, un guillemet, une apostrophe. Ne touche pas aux lignes qui parlent de broches (`P_LORA_...`, `P_ETH_...`). Enregistre avec Ctrl+S.

Le mot de passe d'administration est écrit dans le M5 au tout premier démarrage. Il se change ensuite par la commande password de la console série, pas en recompilant.

## Étape 5 : Compiler et envoyer le Firmware ON6DP dans le M5

Le Module prinicipal Core est branché en USB, antenne vissée.

Dans PowerShell, copie ces deux lignes en remplaçant COM11 par ton numéro de port :

```powershell
cd $env:USERPROFILE\M5-Stack-Meshcore-Firmware
& "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe" run -e M5Stack_Core_repeater_lan_mqtt -t upload --upload-port COM11
```

Cette commande fait tout : elle télécharge les outils et les bibliothèques, compile, puis envoie le résultat dans le M5. La première fois, compte 5 à 10 minutes ; les fois suivantes, moins d'une minute.

C'est réussi quand la dernière ligne affiche **`[SUCCESS]`**. Le M5 redémarre tout seul.

Si tu n'as pas de module LAN de M5 Stack, la même commande fonctionne : le firmware détecte l'absence du module et utilise le WiFi.

La commande doit être lancée depuis le dossier du projet (d'où la ligne cd). Lancée ailleurs, elle répond « NotPlatformIOProjectError ».

## Étape 6 : Premier démarrage et lecture de l'écran

Si tout s'est bien passé, au démarrage, l'écran affiche quelques secondes « Firmware ON6DP v1.0 » avec la date de compilation, puis la page "État".

<img src="guide-debutant/ecran-demarrage.jpg" width="420" alt="Écran de démarrage : Firmware ON6DP v1.0, date de compilation, MeshCore v1.18.0" />

*L'écran de démarrage. La date est celle du jour où le firmware a été compilé : c'est le moyen de vérifier que le nouveau firmware est bien installé.*

Le bandeau bleu du haut donne le nom du repeater et le numéro de la page. (1/4)

### **<u>Sur la page 1 : État</u>**

C'est la page de contrôle. Tout va bien quand la ligne réseau (LAN ou WiFi) montre une adresse IP en vert et que la ligne MQTT indique « connecte » en vert. On y lit aussi la fréquence, la modulation, la puissance, le temps écoulé depuis le démarrage et l'heure UTC, réglée automatiquement par le réseau.

<img src="guide-debutant/page-etat.jpg" width="420" alt="Page État : adresse IP et MQTT en vert" />

*La page État d'un repeater en bon fonctionnement, ici relié par WiFi.*

### **<u>Sur la page 2 : Radio</u>**

Elle compte les paquets reçus et émis et donne la qualité du dernier signal entendu : RSSI (force du signal) et SNR (rapport signal sur bruit). Si le compteur « Recus » augmente, la radio et l'antenne fonctionnent.

<img src="guide-debutant/page-radio.jpg" width="420" alt="Page Radio : compteurs de paquets, RSSI et SNR" />

*La page Radio après quelques minutes : des paquets reçus, un RSSI de -74 dBm.*

### **<u>Sur la page 3 : Réseau</u>**

Elle détaille la liaison : câble ou WiFi, adresse IP, heure NTP, serveur MQTT et nombre de messages publiés. C'est aussi depuis cette page qu'on lance le mode configuration.

<img src="guide-debutant/page-reseau.jpg" width="420" alt="Page Réseau : Ethernet connecté, heure synchronisée, MQTT connecté" />

*La page Réseau avec le câble branché sur le module LAN.*

### **<u>Sur la page 4 : Voisins</u>**

Elle liste les autres repeaters entendus en direct, avec l'ancienneté du dernier contact et le SNR. Elle reste vide tant qu'aucun repeater voisin n'a émis d'annonce, ce qui peut prendre plusieurs heures.

<img src="guide-debutant/page-voisins.jpg" width="420" alt="Page Voisins, encore vide" />

*La page Voisins juste après l'installation : aucun voisin entendu pour l'instant.*

### **<u>Et les mise à jour....</u>**

Quand une nouvelle version du firmware est publiée, la dernière ligne de la page État passe en orange : « MAJ dispo v1.0 \> v1.1 ». Le M5 prévient seulement ; pour installer la nouvelle version, refais l'étape 3 (récupérer la nouvelle version) puis l'étape 5.

<img src="guide-debutant/avis-mise-a-jour.jpg" width="420" alt="Page État avec la ligne orange MAJ dispo" />

*L'avis de mise à jour sur la dernière ligne (ici un numéro de version d'essai).*

## A quoi servent les 3 boutons ?

Le rôle de chaque bouton est rappelé en bas de l'écran. Un appui long dure environ une seconde.

| Bouton                                  | Appui court                                       | Appui long                                      |
|-----------------------------------------|---------------------------------------------------|-------------------------------------------------|
| Gauche : **PAGE**                       | Page suivante                                     | Page précédente                                 |
| Milieu : **ADVERT**                     | Annonce locale (entendue par les voisins directs) | Annonce « flood » (relayée dans tout le réseau) |
| Milieu, sur la page Réseau : **CONFIG** | Rappel à l'écran                                  | Ouvre le mode configuration                     |
| Droite : **ECRAN**                      | Luminosité : forte, faible, éteint                | Redémarrage du M5                               |

L'écran s'éteint tout seul après 5 minutes. Le premier appui sur un bouton le rallume, sans rien déclencher d'autre. Le repeater continue de fonctionner écran éteint.

## Étape 7 : Régler le Wifi 

Avec le module LAN emboité sur les autres modules et un câble réseau branché, il n'y a rien à faire : le M5 obtient son adresse IPv4tout seul. Le WiFi sert quand il n'y a pas de câble, par exemple en démonstration. Le M5 retient **deux réseaux**, typiquement celui de la maison et le partage de connexion du téléphone, et se connecte à celui qu'il trouve.

1.  Va sur la page **Réseau** avec le bouton de gauche. Le bouton du milieu s'appelle alors CONFIG.

2.  Fais un appui long sur ce bouton. Le M5 ouvre son propre réseau WiFi, nommé ON6DP-M5, et affiche un mot de passe à 8 chiffres, différent à chaque fois

3.  Sur ton téléphone, connecte-toi à ce réseau WiFi avec le mot de passe affiché. Le téléphone signale « pas d'accès à Internet » : c'est normal, reste connecté.

4.  Ouvre le navigateur à l'adresse http://192.168.4.1

5.  Saisis le nom et le mot de passe de tes réseaux WiFi, puis appuie sur Enregistrer. Le mode configuration se ferme et le M5 se connecte.

Le WiFi du M5 ne fonctionne qu'en **2,4 GHz**. Si tu utilises le partage de connexion d'un téléphone, vérifie qu'il n'est pas réglé sur 5 GHz uniquement.

La même page permet de changer le serveur MQTT. Pour quitter sans rien modifier, appuie sur le bouton du milieu ; le mode se ferme aussi tout seul après 10 minutes.

## Et en cas de problème.....

| Ce que tu observes                                 | Cause probable                                         | Solution                                                                                               |
|----------------------------------------------------|--------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| pio n'est pas reconnu                              | PowerShell ne connaît pas le raccourci                 | Utilise la commande complète de l'étape 5, avec le chemin vers pio.exe                                 |
| « NotPlatformIOProjectError »                      | Commande lancée hors du dossier du projet              | Refais d'abord la ligne cd de l'étape 5                                                                |
| « No serial data received » pendant l'envoi        | Mauvais port COM, ou câble USB de charge seule         | Vérifie le numéro dans le Gestionnaire de périphériques ; change de câble                              |
| L'écran reste sur « Please wait »                  | La radio ne répond pas                                 | Vérifie les interrupteurs 4, 6 et 10 du module LoRa (étape 1)                                          |
| Ligne LAN : « module absent »                      | Module LAN mal emboîté ou absent                       | Appuie fermement sur la pile de modules ; sans module LAN, c'est normal                                |
| Ligne LAN : « cable debranche »                    | Câble réseau débranché                                 | Branche le câble, ou règle le WiFi (étape 7)                                                           |
| MQTT : « deconnecte » alors que le réseau est vert | Adresse du serveur MQTT erronée ou serveur injoignable | Vérifie le serveur dans le mode configuration                                                          |
| Erreur de compilation après une modification       | Faute de frappe dans platformio.ini                    | Annule tes modifications : `git checkout -- variants/m5stack_core/platformio.ini`, puis refais l'étape 4 |

Pour voir ce que le M5 raconte pendant qu'il fonctionne, ouvre la console série (Ctrl+C pour la quitter) :à partir de Powershell

```powershell
& "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe" device monitor -p COM11 -b 115200
```

Le code source et la notice technique complète sont sur [github.com/on6dp/M5-Stack-Meshcore-Firmware](https://github.com/on6dp/M5-Stack-Meshcore-Firmware).

73, Paul — ON6DP
