# Rouge Feu Najib — Builder 3DS

Site builder du portage natif Nintendo 3DS de Pokémon Rouge Feu réalisé pour Najib, adapté du projet **Emerald 3DS by Zallax and contributors**.

## Comment ça marche

1. Ouvre le site dans ton navigateur (pensé pour Safari sur iPhone).
2. Dépose ta propre ROM Pokémon Rouge Feu US 1.0 (`.gba`).
3. Le site la vérifie **100 % en local** : taille, en-tête cartouche et empreinte SHA1, calculés dans ton navigateur.
4. Si la ROM est conforme, le site génère un `rouge-feu-najib.zip` contenant le programme `3ds/rouge-feu-najib-v0.4.3dsx` et ta ROM renommée `3ds/rouge-feu-najib/firered.gba`, prêts à copier sur la carte SD (transfert Wi-Fi via ftpd, lancement par le Homebrew Launcher).

**Traitement 100 % local : ta ROM n'est jamais envoyée sur un serveur.** Ce dépôt ne contient aucune ROM et aucune donnée du jeu ; le programme hébergé ici ne contient que du code et lit les données depuis ta ROM au démarrage sur la 3DS.

Note technique : le programme est stocké encodé en base64 (`assets/rouge-feu-najib-v0.4.3dsx.b64`) et décodé par le navigateur au moment de générer le ZIP.

## Crédits et licence

- Basé sur **Emerald 3DS by Zallax and contributors** — https://github.com/ZallaxDev/emerald-3ds
- Code adapté sous licence **CC BY-NC-SA 4.0** (crédit requis, usage non commercial, partage dans les mêmes conditions).
- Pokémon, Pokémon Rouge Feu et les éléments du jeu sont la propriété de Nintendo, Creatures Inc. et GAME FREAK inc. Projet de fan non officiel, sans affiliation.
