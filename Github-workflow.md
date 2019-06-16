## Branches

## 1. Pull

Elke keer dat een teamlid iets toevoegt, verandert aan zijn code word eerst de gezamenlijk [dev branch](https://github.com/OlafDs/Dating-app) gepullt. Op deze manier zorgen wij er voor dat iedereen aan dezelfde versie van het project werkt.

```
git pull origin master
```

## 2. Commit

Elke keer dat iemand iets verandert of toevoegt commit het teamlid dit naar zijn eigen branch, dit gebeurt bij elke minor change. Op deze manier blijft het overzichtelijk wat wanneer verandert is, en kan er makkelijker gebacktracked worden. In de commit message word gebruik gemaakt van gitmoji om aan te geven waar de change of toevoeging over gaat.

```
git commit -m":lipstick: Added some additional styling to the form"
```

## 3. Push

Als een teamlid klaar is met een major change pusht hij zijn commits. Als hij denkt dat alles werkt maakt hij een pull request aan. Deze pull request moet tenminste door de gitmaster gereviewed worden(Eyob). Het is wel de bedoeling dat iedereen een review request krijgt, zo kunnen er meer mensen naar kijken en kunnen evt issues worden opgevangen.

```
git push
```

## 4. Review

De code word door elk teamlid gereviewed door de teamleden, en word als iedereen het ermee eens is gemerged.

## 5. Merge

Nadat alles is goedgekeurd door iedereen word de code gemerged met de gezamenlijke [dev branch](https://github.com/EyobDejene/TechTeam/tree/dev). Vervolgens gaan wij weer terug naar stap 1, dit is hoe onze Github workflow in elkaar zit