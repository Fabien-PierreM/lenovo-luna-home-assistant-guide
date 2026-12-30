# Lenovo Luna : mini-guide du satellite vocal Home Assistant

Transformer une **Lenovo Smart Clock Essential CD-4N341Y** en horloge locale
et satellite vocal avec [luna-clockd](https://github.com/pullasuti/luna-clockd).
Le modèle Alexa CD-4N342Y n'est pas pris en charge par cette procédure.

## 1. Comprendre les rôles

- **L'horloge avec luna-clockd** : microphones, haut-parleur, mot de réveil,
  affichage, alarmes et interface Web.
- **Home Assistant** : serveur domotique qui fonctionne sur une machine allumée
  en permanence (mini-PC, Raspberry Pi compatible ou machine virtuelle).
- **Assist** : assistant vocal de Home Assistant.
- **Hermès** : logiciel distinct, qui n'intervient pas dans ce guide.

L'horloge n'héberge pas Home Assistant. Sans serveur, ses fonctions locales
restent utilisables, mais la conversation avec Assist nécessite ce serveur.

## 2. Installer Home Assistant

Pour débuter, privilégier **Home Assistant OS**, qui facilite l'installation
des services vocaux locaux. Choisir la procédure adaptée à son matériel :

https://www.home-assistant.io/installation/

Une fois démarré :

1. Ouvrir `http://homeassistant.local:8123` ou `http://IP_DU_SERVEUR:8123`.
2. Créer le compte propriétaire.
3. Renseigner la localisation et le fuseau horaire.
4. Ajouter les appareils domotiques à contrôler.

Pour une machine virtuelle, utiliser un réseau en pont afin que Home Assistant
et l'horloge puissent communiquer sur le réseau local.

## 3. Préparer l'horloge

Sur l'appareil concerné par cette installation, **luna-clockd 1.9.0 a déjà été
installé**. Ne pas refaire le déverrouillage ou l'installation pour l'ajouter
à Home Assistant.

1. Laisser l'horloge terminer son démarrage.
2. Trouver son adresse IP dans la liste des clients du routeur.
3. Ouvrir `http://IP_DE_L_HORLOGE/`.
4. Suivre la demande de validation avec le bouton physique.
5. Vérifier la connexion Wi-Fi et les réglages de l'horloge.

Si le Wi-Fi n'est pas configuré, le projet prévoit un point d'accès
`LenovoClock-XXXX` et une page de configuration à `http://192.168.255.249/`.

**État à la rédaction :** l'installateur a terminé et envoyé le redémarrage,
mais l'accès Web après démarrage n'a pas encore été confirmé.

## 4. Ajouter le satellite à Home Assistant

1. Dans Home Assistant : **Paramètres → Appareils et services**.
2. Configurer l'appareil découvert sous **ESPHome**.
3. S'il n'est pas découvert, ajouter l'intégration ESPHome manuellement avec
   l'IP de l'horloge (port habituel : `6053`).
4. Récupérer la clé de chiffrement dans l'onglet **Home Assistant** de
   l'interface Web de l'horloge, puis la saisir dans Home Assistant.
5. Suivre l'assistant vocal proposé, notamment le test sonore.

La clé reste privée : ne pas la publier sur GitHub.
Il n'est pas nécessaire de reflasher l'horloge avec ESPHome.

## 5. Activer la voix en français

Il faut une chaîne vocale composée de :

| Étape | Fonction | Exemple local |
|---|---|---|
| Reconnaissance vocale | Convertir la voix en texte | Whisper |
| Agent de conversation | Comprendre et exécuter la demande | Home Assistant |
| Synthèse vocale | Lire la réponse | Piper, voix française |

Avec Home Assistant OS :

1. Installer et démarrer les services **Whisper** et **Piper** depuis le
   catalogue d'apps/modules complémentaires, selon la version.
2. Configurer leurs intégrations **Wyoming** lorsqu'elles sont découvertes.
3. Dans **Paramètres → Assistants vocaux**, créer un assistant en français.
4. Choisir Home Assistant comme agent, Whisper pour la reconnaissance et
   Piper avec une voix française pour la réponse.
5. Affecter cet assistant au satellite dans ses réglages Home Assistant.
6. Choisir un mot de réveil disponible, par exemple **Okay Nabu**.
7. Exposer à Assist les entités que l'on souhaite contrôler.

Whisper peut être lent sur du matériel peu puissant. Home Assistant Cloud
constitue une option vocale payante si l'on préfère éviter ces services locaux.

Documentation officielle :
https://www.home-assistant.io/voice_control/

## 6. Tester

- Vérifier que le commutateur physique du microphone n'est pas sur muet.
- Dire le mot de réveil, puis « Mets un minuteur de deux minutes ».
- Tester « Allume la lumière du salon », après avoir ajouté et exposé cette
  lumière à Assist.
- Vérifier la réponse sonore, puis les alarmes et la luminosité dans le Web.

Le fonctionnement vocal complet n'a pas encore été testé sur cette installation :
Home Assistant reste à installer et à configurer.

## 7. Finaliser l'accès et les sauvegardes

- Garder la sauvegarde des partitions dans un emplacement privé : elle contient
  des données propres à l'appareil. Une copie de la partition `data` faite en
  fonctionnement n'est pas une sauvegarde à froid.
- Une fois tout fonctionnel, ajouter une clé SSH publique dans l'interface,
  puis vérifier l'accès SSH avant de reverrouiller ADB avec `luna-unlock --lock`.
- ADB déverrouillé donne un accès root sans authentification, notamment sur
  le réseau ; ne pas exposer ce port à Internet.
- **Cas de cet appareil :** le contrôle préalable a signalé des erreurs de
  lecture ECC de la flash. L'installation a été poursuivie en ignorant ce
  contrôle, à la demande du propriétaire. La réussite de l'installation et
  des sommes de contrôle de sauvegarde ne garantit pas la santé de la flash.
  Ne pas généraliser ce contournement à d'autres appareils.

## Dépannage rapide

| Symptôme | Vérification |
|---|---|
| Page Web inaccessible | IP actuelle dans le routeur, démarrage terminé, même LAN |
| Pas de découverte ESPHome | Ajout manuel par IP, isolation Wi-Fi/VLAN et mDNS |
| Pas de réponse vocale | Micro non muet, assistant affecté, services vocaux démarrés |
| Commande domotique refusée | Appareil ajouté à Home Assistant et entité exposée à Assist |
| Retour au logiciel Lenovo souhaité | Alarme + Volume bas pendant 12 s selon la documentation Luna |

Le premier maintien revient au logiciel d'origine ; répéter cette combinaison
dans le logiciel d'origine déclenche la réinitialisation usine et efface les données.
La restauration complète des images de partitions n'est pas documentée comme
testée par le projet.

## Sources

- [luna-clockd](https://github.com/pullasuti/luna-clockd)
- [Détails et installation Luna](https://github.com/pullasuti/luna-clockd/blob/master/DETAILS.md)
- [luna-unlock](https://github.com/pullasuti/luna-unlock)
- [Installation Home Assistant](https://www.home-assistant.io/installation/)
- [Assist](https://www.home-assistant.io/voice_control/)

Guide communautaire rédigé le 30 décembre 2026. Les libellés de menus peuvent
varier selon la version. Aucune sauvegarde, clé API ou donnée de réseau privée
n'est incluse.
