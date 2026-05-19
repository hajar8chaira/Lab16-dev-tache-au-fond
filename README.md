# LAB 16 - Gestion des Services en tâche de fond : Foreground Service et Bound Service
**Cours :** Programmation Mobile : Android avec Java  
**Étudiant :** Hajar Chaira

---

## 1. Objectif pédagogique
L'objectif de ce laboratoire est de maîtriser la gestion des tâches en arrière-plan sous Android par le biais des services. L'application développée met en œuvre un chronomètre persistant. Elle s'appuie sur deux concepts fondamentaux : un **Foreground Service** (service de premier plan lié à une notification système persistante pour éviter sa destruction par le système) et un **Bound Service** (service connecté permettant une communication bidirectionnelle avec l'activité principale pour synchroniser l'affichage graphique en temps réel).

---

## 2. Aperçu visuel du projet et Démonstration

### Captures d'écran de l'exécution du projet

| Chronomètre actif dans l'application | Notification persistante en arrière-plan |
| :---: | :---: |
| ![Interface Chronomètre](img-lab16-dev/1.png) | ![Notification persistante](img-lab16-dev/2.png) |
| Interface utilisateur affichant le chronomètre synchronisé en direct grâce au cycle d'actualisation de l'activité | Notification active affichée dans le tiroir système montrant le décompte en arrière-plan |

---

## 3. Démonstration Vidéo
La vidéo ci-dessous illustre le fonctionnement global de l'application : l'activation du chronomètre, l'affichage instantané de la notification système correspondante, la persistance du décompte de temps lorsque l'application est placée en arrière-plan, et l'arrêt complet libérant les ressources système.

<video src="img-lab16-dev/video.mp4" controls="controls" style="max-width: 100%;">
</video>

---

## 4. Architecture et Réalisation minimale

### Étape 1 : Conception de la classe de Service
Un composant de service autonome héberge le cœur logique du chronomètre. Il implémente un binder personnalisé permettant à l'activité de s'y connecter et de lire l'état des compteurs. Un exécuteur de tâches périodiques incrémente le temps à intervalle d'une seconde et pilote les requêtes de mise à jour de la notification de premier plan.

### Étape 2 : Configuration du Manifeste et des Droits de Sécurité
Le service est déclaré au sein du fichier manifeste de l'application avec un type de service spécifique pour se conformer aux exigences d'Android 14. Les permissions système d'exécution de service de premier plan et d'autorisation d'affichage des notifications sont déclarées pour prévenir les rejets de sécurité du système d'exploitation.

### Étape 3 : Élaboration de l'Interface Utilisateur
L'interface de l'application est conçue de manière minimaliste à l'aide d'un conteneur linéaire centré. Elle présente un affichage textuel de grande taille pour le compteur de temps ainsi que deux boutons d'action permettant de démarrer le service et d'ordonner son arrêt complet.

### Étape 4 : Synchronisation de l'Activité Principale
La classe de contrôle implémente l'interface de connexion de service pour s'associer au composant d'arrière-plan dès sa création. Au démarrage, elle initialise une tâche répétitive de rafraîchissement sur le fil d'exécution principal qui interroge à intervalle régulier la valeur actuelle du chronomètre afin de mettre à jour dynamiquement l'affichage textuel visible par l'utilisateur.

---

## 5. Compétences acquises
* **Maîtrise du cycle de vie des Services :** Différenciation et mise en œuvre conjointe des services démarrés (Started) et connectés (Bound) sous Android.
* **Sécurisation et conformité système :** Intégration des permissions requises pour les services de premier plan et les notifications persistantes.
* **Synchronisation asynchrone :** Communication inter-composants et rafraîchissement d'interface graphique synchronisé via des mécanismes de communication non-bloquants.

---
**Rapport de TP - 2026**
