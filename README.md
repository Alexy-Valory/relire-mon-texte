# relire-mon-texte

**Un skill Claude qui relit tes textes en français avant publication.** Il enlève les tics d'écriture de l'IA, signale les chiffres sans source, et n'invente rien pour faire joli.

![Avant : « Dans un monde en constante évolution, l'IA s'impose comme un allié incontournable. » Après : « L'IA peut automatiser certaines de vos tâches et vous faire gagner du temps. »](images/avant-apres.png)

Le skill de ce genre le plus connu que j'ai trouvé, humanizer, est écrit pour l'anglais. Celui-ci part des tics du français : « Dans un monde où… », « N'hésitez pas à… », « permettant ainsi de… », les mots calqués sur l'anglais, le « tu » et le « vous » mélangés.

## Installer

Colle ça dans Claude Code :

```text
Installe ce skill dans mes skills personnels : https://github.com/Alexy-Valory/relire-mon-texte
Montre-moi le fichier SKILL.md avant, puis confirme que /relire-mon-texte marche.
```

Ou dans un terminal, avec Node.js :

```bash
npx skills add Alexy-Valory/relire-mon-texte -g -a claude-code
```

Tu préfères à la main ? Copie [`SKILL.md`](SKILL.md) dans `C:\Users\TON-NOM\.claude\skills\relire-mon-texte\` (Mac et Linux : `~/.claude/skills/relire-mon-texte/`).

Sans Claude Code, copie le contenu de `SKILL.md` dans ton assistant et colle ton texte en dessous.

## L'utiliser

```text
/relire-mon-texte mon-article.md
```

Ou simplement : « relis mon texte, je peux publier ? »

Tu reçois un verdict, les faits à confirmer, ce qui change, puis la version corrigée. Ton fichier n'est pas modifié.

## Un vrai exemple

Le texte de départ, écrit exprès avec tous les défauts :

> Dans un monde en constante évolution, l'intelligence artificielle s'impose comme un allié incontournable. […] De plus, elle permet d'automatiser vos tâches, permettant ainsi de gagner un temps précieux. Par ailleurs, de nombreuses études montrent que les associations gagnent 10 heures par semaine.

Ce que le skill a rendu :

> **Verdict : presque, 2 points à régler**
>
> L'intelligence artificielle peut automatiser certaines de vos tâches et vous faire gagner du temps. De nombreuses études montrent que les associations gagnent 10 heures par semaine [À CONFIRMER].

Sur un petit message normal, il a répondu « tu peux envoyer » et n'a rien changé.

## Ce qu'il vérifie

| Famille | Exemples |
|---|---|
| Les faits | chiffre sans source, promesse impossible à tenir, « j'ai testé » à confirmer |
| Le vide | « Dans cet article, nous allons voir », « En conclusion » |
| L'emphase | révolutionnaire, incontournable, « ce n'est pas seulement… c'est… » |
| Le rythme | listes de trois, « De plus », « Par ailleurs », phrases de même longueur |
| Le français traduit | « faire sens », « adresser un problème », Majuscules Partout |
| La mise en forme | gras partout, un émoji par puce |

Les 16 points sont dans [`SKILL.md`](SKILL.md). C'est un fichier texte, sans programme : tu peux tout lire et tout changer.

## Deux versions, toutes les deux gratuites

| | Ici, sur GitHub | [Sur alexybuild.fr](https://alexybuild.fr/guides/relecture?utm_source=github&utm_medium=readme&utm_campaign=relire-mon-texte) |
|---|---|---|
| Les tics de l'IA et les faits à confirmer | oui | oui |
| Un fichier `ma-voix.md` pour qu'il écrive comme toi | non | oui |
| Il te propose une règle à garder à chaque correction | non | oui |
| Le guide d'installation pas à pas | non | oui |
| Ce que je demande | rien | ton prénom et ton e-mail |

Tu ne reçois d'autres mails que si tu coches la case.

## Les limites

- Il ne sait pas si un chiffre est vrai. Il te dit qu'il manque une preuve, à toi de vérifier.
- Claude repère déjà une partie de ces défauts tout seul. Le skill sert à avoir la même relecture à chaque fois, sans ajout inventé.
- Il n'est pas fait pour tromper un détecteur d'IA, et je ne promets rien là-dessus.
- Testé avec Claude Code sur quelques textes courts, pas sur un roman.

## Une idée, un tic qui manque ?

Ouvre une [issue](https://github.com/Alexy-Valory/relire-mon-texte/issues) avec la phrase qui t'agace. Évite d'y coller un texte privé, tout le monde peut la lire.

## Qui fait ça ?

[Alexy Build](https://alexybuild.fr/?utm_source=github&utm_medium=readme&utm_campaign=relire-mon-texte) : je construis avec l'IA sans être développeur, et je montre tout sur [YouTube](https://www.youtube.com/@AlexyBuild).
Pour aller plus loin : [Skills Claude, c'est quoi et comment créer le tien](https://alexybuild.fr/blog/skills-claude?utm_source=github&utm_medium=readme&utm_campaign=relire-mon-texte).

En anglais, regarde [humanizer](https://github.com/blader/humanizer) et la page [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) de Wikipédia. Rien n'en est copié ici.

## Licence

[MIT](LICENSE) : tu peux l'utiliser, le modifier et le partager, même pour ton travail. Projet indépendant, sans lien avec Anthropic.
