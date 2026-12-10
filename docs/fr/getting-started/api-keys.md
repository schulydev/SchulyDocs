---
sidebar_position: 9
title: "Clés API et API publique"
---

# Clés API et API publique

Une clé API permet à un script ou à un outil d'utiliser tes données scolaires sans connexion dans le
navigateur. Elle fonctionne avec une application d'IA via MCP et avec une partie de l'API REST. Une clé
n'atteint que tes propres données.

::: warning Traite une clé comme un mot de passe
Quiconque a la clé peut lire ce que tu as autorisé. Schuly ne l'affiche qu'une seule fois. Si elle fuit,
révoque-la.
:::

## Créer une clé

1. Ouvre [app.schuly.dev](https://app.schuly.dev) et connecte-toi.
2. Dans la barre latérale, sous **AI**, choisis **MCP**.
3. Sous **API keys**, choisis **Create key**.
4. Saisis un nom, choisis quand la clé expire et définis les autorisations pour chaque domaine.
5. Copie la clé et garde-la en lieu sûr. Schuly ne l'affiche plus ensuite.

Les clés commencent par `schuly_pat_`. Les anciennes clés qui commencent par `schuly_mcp_` continuent de
fonctionner.

## Choisir ce qu'une clé peut faire

Pour chaque domaine, comme les notes ou les examens, choisis **Off**, **Read** ou **Read & write**. Une
clé ne fonctionne que là où tu l'as autorisé, et tu peux modifier les autorisations plus tard. Le
changement s'applique tout de suite. La liste des clés indique où chaque clé fonctionne (MCP, API REST) et
ses portées (scopes).

## Appeler l'API

Envoie la clé comme jeton Bearer :

```sh
curl -H "Authorization: Bearer schuly_pat_YOUR_KEY" https://<server>/api/Exams
```

Remplace `<server>` par l'adresse de ton serveur Schuly. Une clé ne peut appeler que les opérations
listées dans le document OpenAPI public, et chacune exige la portée indiquée. Tout autre point d'accès
répond `403`. Le document se trouve ici :

```text
https://<server>/openapi/public.json
```

## Limites

- Chaque clé est limitée à 120 requêtes par minute et 10 000 requêtes par jour.
- Tu peux avoir au maximum 10 clés actives et créer au maximum 10 clés par heure.
- Les corps de requête sont limités à 1 Mo.
- Si tu dépasses une limite, l'API répond `429` avec un en-tête `Retry-After`. Attends ce nombre de secondes, puis réessaie.
- Une clé sans date d'expiration expire après 90 jours.

## Voir l'activité et révoquer une clé

Ouvre une clé et choisis **Recent activity** pour voir ses derniers appels : l'interface (MCP ou REST),
la méthode, la route et le résultat. Schuly n'enregistre pas le contenu des requêtes. Pour arrêter une
clé, choisis **Revoke**. Elle cesse de fonctionner immédiatement.
