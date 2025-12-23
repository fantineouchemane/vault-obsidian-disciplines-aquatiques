Accueil : [[010-Accueil-Sports aquatiques]]
Les sports aquatiques peuvent être regroupés en différentes catégories selon leur milieu et mode de pratique. 

## Catégories 

Chaque catégorie présente 3 sports avec leurs caractéristiques. il est important de noter que ce sont des listes exhaustives, même si des variantes sont citées dans chaque catégorie.

[[040-Sports en piscine]]
[[050-Sports de glisse]]
[[060-Sports de rame]]
[[070-Sports à voile]]
[[080-Sports subaquatiques]]

Le tableau ci-dessous propose une **classification transversale** des disciplines aquatiques selon leur niveau d’**intensité** physique et de **technicité**, à partir des tags attribués à chaque sport. Cette vue dynamique illustre une logique **CMS** : les sports sont classés automatiquement selon leurs **métadonnées** grâce au plugin Dataview. 

```dataview
TABLE WITHOUT ID

  file.link AS "Sport",

  choice(contains(file.etags, "#intense"), "🔥", "") AS "Intensité",

  choice(contains(file.etags, "#technique"), "🧠", "") AS "Technicité"

FROM #sport

SORT file.name ASC
```
