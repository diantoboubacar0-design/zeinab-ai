# ZEINAB AI — Assistant personnel

ZEINAB AI est un espace personnel en français pour organiser les tâches, projets, notes et réflexions. Le dépôt est indépendant de ColiGo.

## Démarrer
Ouvrez `index.html` dans un navigateur moderne, ou lancez un serveur local :
```bash
python -m http.server 8000
```
Puis visitez `http://localhost:8000`.

## Fonctions disponibles
- Tableau de bord personnel.
- Tâches avec échéance, priorité et statut.
- Projets personnels.
- Notes et journal.
- Préparation de demandes et modèles de travail.
- Export/import JSON de vos données.
- Interface adaptée au mobile.

## Important — état réel
La version actuelle propose un espace de productivité et une connexion facultative à un modèle Ollama installé sur le même ordinateur. Aucun abonnement ni clé API n'est nécessaire. Les messages envoyés à ZEINAB sont transmis à l'instance Ollama locale. La recherche web, Gmail, le calendrier et les rappels en arrière-plan ne sont pas encore intégrés. Les données de tâches restent dans le navigateur.

## Sécurité
- Aucune clé API ni aucun mot de passe dans le dépôt.
- Toute intégration future devra protéger les secrets côté serveur.
- Aucune action sensible automatique.
- Validation explicite obligatoire avant envoi, publication, achat, paiement, suppression ou changement sensible.

Consultez [le guide de connexion IA locale](docs/LOCAL_AI.md), [le guide d'utilisation](docs/USAGE.md), [la sécurité](docs/SECURITY.md), [la confidentialité](docs/PRIVACY.md) et [la feuille de route](docs/ROADMAP.md).
