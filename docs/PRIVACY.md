# Confidentialité et cycle de vie des données

## Version actuelle
L'application stocke les tâches, projets, notes et entrées du journal dans `localStorage` du navigateur. Les données restent sur le profil de navigateur et l'appareil où elles sont saisies. Elles ne sont pas chiffrées par cette application, synchronisées ni sauvegardées à distance.

## Bonnes pratiques
- Ne saisissez pas de mots de passe, codes de récupération, informations bancaires ou secrets.
- Protégez votre session utilisateur et votre appareil.
- Exportez vos données avant de changer de navigateur ou d'appareil.
- Un export JSON peut contenir des informations personnelles : gardez-le privé.
- Utilisez « Effacer mes données » pour supprimer les données de l'application sur cet appareil.

## Évolutions futures
Toute synchronisation, mémoire distante, intégration de compte ou traitement par un fournisseur IA nécessitera une information claire, un choix explicite, des permissions minimales et un mécanisme de suppression.
