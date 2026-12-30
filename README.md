# Relais OAuth de MyDay

Cette page, publiée sur GitHub Pages à l'adresse https://micael-git.github.io/myday-oauth/, reçoit le retour de la connexion Google et renvoie immédiatement le navigateur vers MyDay : https://myday-4781.apps.grok.bot/api/connectors/google/callback.

Seuls les paramètres `code`, `state`, `error`, `error_description` et `scope` sont transmis. La destination est fixe. La page n'enregistre ni ne stocke aucune donnée.
