# Sèdo

**La parole devient trace.**

Sèdo est un logiciel de dictée vocale médicale. Vous maintenez une touche, vous parlez, vous relâchez : le texte s'écrit là où se trouve votre curseur, dans votre logiciel métier, votre messagerie ou votre traitement de texte.

- **Tout reste sur votre ordinateur.** La voix est transcrite sur place ; aucun son ni aucun texte n'est envoyé sur Internet.
- **Vocabulaire médical.** Des dizaines de milliers de termes, médicaments et actes, organisés par spécialité, et l'apprentissage de vos propres mots.
- **Mise en forme.** Ponctuation dictée, nombres, unités, doses, tensions, sigles.

## Télécharger

> Version d'essai : Sèdo est encore en cours de mise au point.

| Votre ordinateur | Fichier |
|---|---|
| Mac à puce Apple (M1, M2, M3, M4) | [Télécharger la dernière version](https://github.com/Thieum21/sedo/releases/latest/download/Sedo-mac-puce-apple.dmg) |
| Mac Intel | bientôt |
| Windows | bientôt |

Pour savoir quel Mac vous avez : menu Pomme → « À propos de ce Mac ». Si la ligne « Puce » indique Apple M1, M2, M3 ou M4, prenez la version « puce Apple ».

## Installer sur Mac

1. Ouvrez le fichier `.dmg` téléchargé et glissez **Sèdo** dans le dossier **Applications**.
2. Ouvrez Sèdo depuis Applications. Au premier lancement, macOS affiche un avertissement, car l'application n'est pas encore signée auprès d'Apple : allez dans **Réglages Système → Confidentialité et sécurité**, descendez jusqu'au message concernant Sèdo et cliquez sur **Ouvrir quand même**. Une seule fois.
3. Un assistant vous guide pour les autorisations, avec un bouton pour chacune : **Microphone**, **Accessibilité** (écrire au curseur) et **Surveillance de l'entrée** (la touche de dictée). Quittez puis relancez Sèdo après les avoir accordées.
4. Saisissez votre **numéro RPPS** : Sèdo retrouve votre nom et votre spécialité, et charge les lexiques qui vous concernent. Si le numéro n'est pas trouvé, le bouton « Télécharger l'Annuaire Santé » (fichier public, une ou deux minutes) permet une nouvelle recherche.
5. Sèdo télécharge ensuite son moteur de reconnaissance (environ 2,5 Go, une seule fois), en arrière-plan : vous pouvez déjà dicter pendant ce temps. Le moteur rapide est pris au lancement suivant. Laissez l'ordinateur connecté à Internet pendant ce premier téléchargement ; ensuite, la dictée ne passe plus jamais par Internet.

Sèdo n'a pas de fenêtre principale : son icône se trouve dans la barre de menus, en haut de l'écran. Un clic dessus ouvre le panneau.

Le guide illustré **« Découvrir Sèdo »** est dans le fichier `.dmg`, à côté de l'application, et joint à chaque version sur la [page des versions](https://github.com/Thieum21/sedo/releases/latest) (`Decouvrir-Sedo.html`, à ouvrir dans votre navigateur).

## Mettre à jour

À partir de la version 0.5.612, Sèdo vérifie une fois par jour si une nouvelle version est publiée. Si c'est le cas, une notification apparaît et le menu de l'icône propose **« Nouvelle version … disponible — Télécharger… »**. Téléchargez le `.dmg`, glissez Sèdo dans Applications en choisissant **Remplacer**, puis relancez-le. Votre profil, vos mots appris, vos comptes rendus types et vos réglages sont conservés. Rien ne s'installe tout seul, et la vérification n'envoie aucune donnée (Réglages › Avancé pour la couper ou la faire à la demande).

Version plus ancienne : téléchargez une fois la dernière version avec le lien ci-dessus ; les suivantes vous seront annoncées.

## Prise en main

### Dicter

- Cliquez dans un champ de texte, **maintenez la touche Option droite (⌥ à droite de la barre d'espace)**, parlez, **relâchez**. Le texte apparaît sous le curseur moins d'une seconde plus tard.
- Autres façons de déclencher la dictée (Réglages › Dictée) : **quatre doigts posés** sur le trackpad, un **bouton de la souris** (molette, boutons latéraux), ou le bouton d'un **micro de dictée** (Philips SpeechMike et autres, version 0.5.612 et suivantes) : « Choisir le bouton… », appuyez trois ou quatre fois sur le bouton voulu, puis choisissez « un appui démarre, un appui termine » ou « maintenir pendant la dictée ».
- **Dictée longue, mains libres** : deux appuis rapides lancent la dictée, un appui la termine. Oubliée, elle s'arrête seule après une minute sans parole.
- **Dictez la ponctuation** : « point », « virgule », « deux points », « à la ligne », « nouveau paragraphe », « point d'interrogation », « ouvrir la parenthèse / fermer la parenthèse ».
- Les nombres et les unités s'écrivent seuls : « hémoglobine onze virgule deux grammes par décilitre » → *Hémoglobine 11,2 g/dL* ; « tension treize sur huit » → *Tension 13/8* ; « douze semaines d'aménorrhée plus trois jours » → *12 SA + 3* ; « Doliprane mille un à deux comprimés » → *Doliprane 1000, 1 à 2 comprimés*. Dans le doute sur un nombre, Sèdo garde les mots dictés plutôt que d'écrire un chiffre faux.

### Corriger une fois, ne plus corriger

Un mot médical mal reconnu ? **Corrigez-le à la main dans le texte** : quelques secondes plus tard, Sèdo propose de l'apprendre. Une correction faite deux fois est apprise toute seule ; un nom de patient ou un nombre ne l'est jamais. Panneau › **« Corrections à apprendre… »** : ce qui attend, et ce qui a été appris récemment, avec « Annuler ».

### Comptes rendus types

1. Commencez la dictée par **« compte rendu type »** suivi de son nom : « Compte rendu type césarienne… ». Ces mots, et eux seuls, ouvrent un compte rendu type.
2. Un panneau s'ouvre et se remplit pendant que vous parlez. Annoncez chaque rubrique (« indication… », « Apgar… », « poids de naissance… »).
3. Ce qui manque ou paraît douteux apparaît en orange « à vérifier ». Pour une rubrique absente, dites sa valeur : « Transfusion zéro » plutôt que « pas de transfusion ».
4. Cliquez sur **Valider** : la dictée s'arrête et le compte rendu est collé. Rien n'est collé sans votre validation.

Vos propres trames : Réglages › Gabarits › « Nouveau compte rendu type », à partir d'un de vos comptes rendus (texte collé ou document Word).

### Correspondants et signature

- Réglages › **Correspondants** : choisissez une ville, un établissement ou un département. Après « docteur » ou « professeur », le nom d'un confrère est écrit comme dans l'Annuaire Santé.
- Dictez « Bien cordialement, Docteur » suivi de votre nom et de votre prénom : Sèdo écrit votre signature telle qu'elle figure dans votre profil.

### Raccourcis

| Action | Raccourci |
|---|---|
| Dicter (maintenir) | Option droite |
| Dictée longue, mains libres | Deux appuis rapides ; un appui pour terminer |
| Apprendre le mot sélectionné | Ctrl + Alt + A |
| Relire la sélection corrigée | Ctrl + Alt + C |
| Annuler la dictée en cours | Échap |

### Un problème ?

- Le bouton **« Dernières dictées… »** du panneau montre ce que Sèdo a entendu et ce qu'il a écrit.
- Panneau › **« Envoyer un rapport à l'équipe Sèdo… »** : décrivez ce qui s'est passé en une phrase, choisissez votre messagerie, relisez et envoyez. Le rapport contient la version, la machine, les réglages et les délais ; depuis la version 0.5.612, il peut joindre aussi les chiffres de vos dictées et les petits passages que vous avez corrigés (quelques mots), que vous relisez et décochez un par un — jamais une dictée entière, un compte rendu type, un nom ni le son. « Voir tout ce qui part » montre le contenu exact.

*Sèdo est en développement actif : cette page est mise à jour à chaque version. Version du document : 0.5.612.*

## Confidentialité

Sèdo ne collecte rien. Vos dictées, votre profil et votre vocabulaire personnel restent dans un dossier de votre ordinateur. La case « Garder mes dictées sur cet ordinateur » (décochée par défaut) conserve vos dictées six mois pour mesurer la reconnaissance ; le bouton « Effacer » supprime tout.
