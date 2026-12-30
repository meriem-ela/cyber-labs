# Enquête : attaque par mot de passe (exercice)

## Contexte
Analyse d'un faux journal de connexion, créé pour m'entraîner.

## Ce que j'ai trouvé
- IP suspecte : 198.51.100.23
- Compte piraté : ali
- Action après la connexion : création d'un nouveau compte (support2)

## Commandes utilisées
- `grep Failed auth.log`
- `grep Accepted auth.log`
- `grep "new user" auth.log`

## Comment se protéger
1. Changer le mot de passe de ali et choisir un mot de passe long et unique
2. Bloquer l'IP de l'attaquant (198.51.100.23)
3. Désactiver puis supprimer le compte support2
4. Activer la double authentification et Fail2ban
