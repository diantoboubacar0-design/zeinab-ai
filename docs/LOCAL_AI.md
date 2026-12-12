# Connexion de ZEINAB à une IA gratuite en local

ZEINAB peut utiliser Ollama installé sur le même ordinateur. Aucun compte cloud, abonnement, paiement ou clé API n'est requis. Le modèle est téléchargé une fois puis exécuté localement ; il utilise les ressources de l'ordinateur.

## 1. Installer Ollama

Télécharge Ollama depuis https://ollama.com/download et installe-le sur ton ordinateur.

## 2. Télécharger un modèle gratuit

Dans PowerShell ou le terminal, exécute :

```powershell
ollama pull qwen2.5-coder:3b
```

Ce modèle est un choix léger de départ. D'autres modèles locaux peuvent être installés et sélectionnés dans ZEINAB. Le téléchargement initial consomme des données Internet.

## 3. Autoriser le site ZEINAB à joindre Ollama

Le navigateur doit être autorisé à contacter le serveur local. Ferme Ollama depuis la zone de notification Windows, puis dans PowerShell définis la variable d'environnement utilisateur :

```powershell
[Environment]::SetEnvironmentVariable("OLLAMA_ORIGINS", "https://diantoboubacar0-design.github.io", "User")
```

Redémarre ensuite Ollama. Si tu utilises une copie locale ouverte depuis `http://localhost`, ajoute aussi cette origine à la variable, séparée par une virgule.

Ne configure jamais une origine publique avec `*` sur un ordinateur contenant des données personnelles. N'expose pas le port Ollama sur Internet.

## 4. Utiliser ZEINAB

1. Démarre Ollama sur ton ordinateur.
2. Ouvre ZEINAB AI.
3. Va dans « Espace assistant ».
4. Clique sur « Tester la connexion ».
5. Sélectionne un modèle installé et écris ton message.

## 5. Parler avec ZEINAB

Dans « Espace assistant », les commandes vocales permettent :
- d'appuyer sur « Parler » et de dicter un message en français ;
- de relire à voix haute les réponses de ZEINAB avec la voix disponible dans le navigateur ;
- d'arrêter immédiatement la lecture vocale.

Autorise l'accès au microphone lorsque le navigateur le demande. Utilise de préférence une version récente de Chrome ou Edge et ouvre le site en HTTPS ou depuis localhost. La disponibilité de la dictée dépend du navigateur et du système. Sur Chrome, la reconnaissance vocale peut utiliser un service de reconnaissance du navigateur et nécessiter Internet ; elle n'est donc pas garantie 100 % hors ligne. La lecture des réponses utilise la synthèse vocale du navigateur et les voix installées sur l'appareil. Le modèle qui rédige les réponses reste Ollama en local.

## Confidentialité et limites

- Les messages de cette conversation sont envoyés à Ollama sur `localhost`, pas à un service cloud.
- ZEINAB n'envoie pas automatiquement les tâches, notes ou journal au modèle.
- L'historique de conversation reste seulement en mémoire de la page et disparaît au rechargement ou à l'effacement.
- Le modèle utilise le processeur et la mémoire de ton ordinateur ; la vitesse et la qualité dépendent du matériel.
- Le téléchargement du modèle nécessite Internet et consomme des données.
- N'envoie jamais de mots de passe, codes de récupération ou informations financières sensibles.
- Les fonctions de recherche web, e-mail, calendrier et rappels ne sont pas incluses dans cette connexion locale.
