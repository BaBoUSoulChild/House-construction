# House-construction

Atelier de conception de meubles : chaque meuble est défini en Python, et le projet génère son
modèle 3D, son plan de débit, sa liste de matériaux et sa notice de montage.

Documentation : [README.md](README.md) (fonctionnement général),
[meubles/README.md](meubles/README.md) (créer un meuble) et
[viewer/README.md](viewer/README.md) (visualiseur et mise en ligne).

## Suivi commun des projets

Une page commune lit GitHub chaque matin et montre au propriétaire, pour tous ses projets, ce qui
l'attend, ce qui est en cours et la prochaine tâche. Elle n'est juste que si GitHub l'est.

- **Labels**, les mêmes dans tous les dépôts : `a-toi` (attend une action ou une décision du
  propriétaire), `en-cours` (posé au début d'une étape, retiré à la fin), `plus-tard`
  (volontairement reporté).
- **Prochaine étape** : la première case non cochée (`- [ ] …`) du corps de l'issue. Une action
  concrète, compréhensible après des semaines d'absence, qui commence par « Propriétaire : »
  quand c'est à lui d'agir.
- **À la fin de chaque tâche** : cocher ce qui est fait, vérifier la prochaine étape, mettre les
  labels à jour. S'il ne reste qu'une action du propriétaire, retirer `en-cours` et poser `a-toi`.
- **PR** : une PR ouverte et prête attend le propriétaire, sans label. La laisser en brouillon
  tant qu'elle n'est pas à relire.
- **Suite du travail** : toujours au moins une issue ouverte qui dit quoi faire ensuite.
- **Issue livrée** : écrire `Closes #N` dans la PR qui la termine, pour que GitHub ferme l'issue à
  la fusion. Une issue livrée mais restée ouverte fausse le suivi.
