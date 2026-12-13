# Què és una Pull Request?

Una **Pull Request** (PR) és una **sol·licitud de fusió**: demanes que els canvis fets en una branca (per exemple `feature/ShoppingCard`) s'incorporin a una altra branca, normalment `main`.

A GitLab el mateix concepte s'anomena **Merge Request**.

## Per a què serveix?

- **Revisar el codi** abans d'incorporar-lo al projecte principal.
- **Discutir** els canvis amb l'equip mitjançant comentaris a línies concretes.
- **Aprovar o demanar canvis** abans de fer el *merge*.
- Executar **proves automàtiques** (CI) abans d'acceptar els canvis.
- Deixar **constància** de què s'ha canviat, per què i qui ho ha aprovat.

## Com funciona (flux bàsic)

1. Crees una branca a partir de `main` i hi fas els teus commits.
2. Puges la branca al repositori remot (`git push origin nom-branca`).
3. A GitHub crees la Pull Request de la teva branca cap a `main`.
4. Un company (o tu mateix) revisa el codi, comenta i aprova.
5. Si hi ha **conflictes**, es resolen.
6. Es fa el **merge** i normalment s'esborra la branca.

## Avantatges

- Millora la **qualitat del codi** gràcies a la revisió.
- Evita que s'introdueixin errors directament a `main`.
- Facilita el **treball en equip** i l'aprenentatge entre companys.
- Queda un **historial** clar de cada funcionalitat.

## Desavantatges

- Afegeix **temps** al procés: cal esperar la revisió.
- Si les PR són molt grans, són **difícils de revisar**.
- Poden aparèixer **conflictes** si la branca triga molt a fusionar-se.
- Requereix **disciplina** de l'equip per revisar a temps.
