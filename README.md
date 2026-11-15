# Pipeline CI Jenkins déclenché par webhook GitHub

Automatisation d'un pipeline Jenkins à chaque `git push`, avec un Jenkins local exposé via un tunnel **ngrok**.

## Fonctionnement

```
git push → GitHub → POST (webhook) → ngrok → Jenkins (localhost:8080) → pipeline
```

1. Le développeur effectue un `git push` vers GitHub
2. GitHub détecte l'événement et envoie une requête HTTP POST vers l'URL configurée
3. Jenkins reçoit la requête et déclenche automatiquement le pipeline

Aucune intervention manuelle n'est nécessaire.

## Problème et solution

GitHub ne peut pas joindre un Jenkins qui tourne sur `localhost`.
**ngrok** crée un tunnel sécurisé entre Internet et la machine locale, et fournit une URL publique.

## Prérequis

- Jenkins (local, port 8080) avec le plugin **GitHub**
- Un dépôt GitHub
- [ngrok](https://ngrok.com/)

## Mise en place

### 1. Exposer Jenkins

```bash
ngrok http 8080
```

ngrok génère une URL publique (ex. `https://abc123.ngrok.io`).

### 2. Webhook GitHub

`Settings → Webhooks → Add webhook`

| Paramètre | Valeur |
|---|---|
| Payload URL | `https://abc123.ngrok.io/github-webhook/` |
| Content type | `application/json` |
| Événements | Push events |

### 3. Jenkins

- Installer le plugin **GitHub**
- Configurer le job / pipeline
- Activer **GitHub hook trigger for GITScm polling**

## Test

1. Modifier le code localement
2. `git push`
3. Vérifier : GitHub envoie le webhook → Jenkins reçoit la requête → le pipeline démarre

## Remarques

- L'URL ngrok (version gratuite) change à chaque redémarrage : mettre à jour le webhook GitHub en conséquence.
- Ne pas exposer Jenkins sans authentification activée.

## Technologies

Jenkins · GitHub Webhooks · ngrok · Git
