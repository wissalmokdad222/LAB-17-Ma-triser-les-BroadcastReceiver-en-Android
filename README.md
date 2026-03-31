#  ReceiverDemo - Guide des Broadcast Receivers Android

Bienvenue dans ce projet pédagogique ! L'objectif ici est de comprendre et de manipuler les différents types de **Broadcast Receivers** sur Android : Dynamique, Statique et Personnalisé.

---

##  Fonctionnalités du Projet

Ce TP illustre trois concepts clés :

1.  **Receiver Dynamique (Mode Avion)** : S'enregistre et se désenregistre via le code. Idéal pour économiser de la batterie et n'écouter que lorsque l'application est active.
2.  **Receiver Statique (Démarrage)** : Déclaré dans le `Manifest`. Il permet à l'application de réagir à un événement système (comme le redémarrage du téléphone) même si elle n'est pas lancée.
3.  **Custom Broadcast** : Création et envoi de nos propres messages à travers l'application.

---

##  Structure du Projet

*   **`MainActivity.java`** : Le centre de contrôle. Permet d'activer/désactiver le receiver du mode avion et d'envoyer un broadcast personnalisé.
*   **`AirplaneModeReceiver.java`** : Gère les changements d'état de la connexion (Mode Avion).
*   **`BootReceiver.java`** : Intercepte l'événement `BOOT_COMPLETED`.
*   **`CustomEventReceiver.java`** : Reçoit et affiche nos messages personnalisés.
*   **`AndroidManifest.xml`** : Contient les permissions nécessaires et la déclaration des receivers statiques.

---

##  Comment tester ?

### 1. Mode Avion (Dynamique)
*   Ouvrez l'application.
*   Cliquez sur **"Activer Receiver Avion"**.
*   Basculez votre téléphone en mode avion.
*   *Résultat :* Un message Toast s'affiche confirmant l'état (Activé/Désactivé).

### 2. Custom Broadcast
*   Cliquez sur le bouton **"Envoyer Custom Broadcast"**.
*   *Résultat :* Vous recevrez un message confirmant la réception du "Bonjour" envoyé par le code.

### 3. Redémarrage (Statique)
*   Éteignez et rallumez votre émulateur (ou utilisez `adb reboot`).
*   *Résultat :* Dès que l'appareil a fini de charger, un Toast apparaît automatiquement.

---

##  Points d'attention (Bonnes Pratiques)

*   **Sécurité** : Nous utilisons `android:exported="false"` dans le Manifest pour éviter que d'autres applications ne piratent nos receivers.
*   **Cycle de vie** : Toujours utiliser `unregisterReceiver()` dans `onDestroy()` pour éviter les fuites de mémoire (Memory Leaks).
*   **Permissions** : N'oubliez pas la permission `RECEIVE_BOOT_COMPLETED` pour le receiver de démarrage.

## Demonstartion video:
![video](https://github.com/user-attachments/assets/dc3b761e-c435-460e-88ea-68830914526f)
