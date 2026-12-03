# 36 — Peut-on demander plus de 2 MW, et à quel coût ?

> Question posée le 03/12/2026 : *« la puissance limite de 7,03 MW veut-elle dire qu'on
> pourrait demander 7 MW à peu près au même prix, et faire une augmentation de puissance
> sans trop de frais ? »*
>
> **Réponse courte : non.** Les 7,03 MW et les 9 112 € relèvent de deux logiques
> indépendantes. Ce document explique pourquoi, et ce qu'il faut demander à Enedis.

---

## 1. Les deux grandeurs n'ont rien à voir entre elles

| | **7,03 MW** | **9 112 € TTC** |
|---|---|---|
| Nature | **plafond réglementaire** du domaine de tension | **prix des travaux réellement nécessaires** |
| Déterminé par | la **distance au poste source** : min(40 MW ; 100/d) | la **longueur de câble** et les **ouvrages à créer** |
| Répond à la question | *« ai-je le droit de rester en HTA ? »* | *« que faut-il construire ? »* |
| Varie avec la puissance ? | non — c'est un plafond fixe pour ce site | **oui, fortement** |

**Le prix ne découle pas du plafond. Il découle des travaux.** Et les travaux dépendent
de la capacité réellement disponible sur le départ.

### D'où viennent les 7,03 MW

L'offre imprime la règle : *« Raccordement dans le domaine de tension de référence
(càd ≤ min(40 MW ; 100/d MW)) »*. Avec 100/d = 7,03 ⇒ **d ≈ 14,2 km** entre le site et le
poste source **ONET**. *(Déduction de la formule ; à faire confirmer.)*

Autrement dit : **au-delà de 7,03 MW, on sort de la HTA et on passe en HTB**, sous maîtrise
d'ouvrage **RTE**. C'est un changement de monde — études longues, coûts sans commune mesure,
délais en années. Le chiffre marque une frontière, pas une réserve.

---

## 2. Pourquoi 9 112 € est bas : la liste de ce qui est à zéro

Le prix est modeste parce que **presque rien n'a été nécessaire** :

| Poste | Dans cette offre |
|---|---|
| Longueur de câble créé | **18 ml** seulement |
| Création de poste HTA ou armoire de coupure | **NON** |
| Création de poste HTB/HTA | **NON** |
| Modification du poste HTB/HTA existant | **NON** |
| Ouvrages sous maîtrise d'ouvrage **RTE** | **aucun** |
| Renforcement de réseau | **aucun** |

**Les 2 MW passent dans la capacité déjà disponible du départ COSTRO.** C'est toute
l'explication du prix. Ce n'est pas un tarif au mégawatt : c'est le coût d'un piquage de
18 mètres sur un réseau qui avait la place.

### La structure tarifaire le confirme

| Composante | Montant HT | Sensible à la puissance ? |
|---|---|---|
| Part fixe dans le terrain d'assiette | 3 863 € | non |
| **Part variable — 18 ml × 145 €/ml** | 2 610 € | **oui, proportionnelle à la longueur** |
| Part fixe hors terrain d'assiette | 6 183 € | non |

**Les deux tiers du montant sont des parts fixes.** Le prix est donc presque insensible à
la puissance… **tant qu'aucun ouvrage supplémentaire n'est requis.** Dès qu'un renforcement
apparaît, on change d'échelle.

---

## 3. Ce qui se passerait à 7 MW

La cartographie Enedis indiquait environ **2,5 MW disponibles** sur le départ le plus
proche. Les 2 MW de l'offre en consomment donc l'essentiel.

À 7 MW, il faudrait très vraisemblablement :

- un **départ dédié depuis le poste source ONET**, à ~14 km — ou
- un **renforcement du départ COSTRO**, voire du **poste source** lui-même, et
- possiblement une **architecture différente** (double dérivation plutôt que simple coupure
  d'artère).

### Un ordre de grandeur, pour fixer les idées

En appliquant la part variable de cette offre (145 €/ml HT) à un départ dédié de 14,2 km :

| Longueur | HT brut | HT après réfaction 40 % |
|---|---|---|
| 18 ml *(offre actuelle)* | 2 610 € | 1 566 € |
| 1 km | 145 000 € | 87 000 € |
| **14,2 km** | **≈ 2 060 000 €** | **≈ 1 240 000 €** |

> ⚠️ **Ce calcul est une illustration, pas un devis.** Un départ dédié ne se chiffrerait pas
> au même tarif unitaire, et d'autres solutions existeraient. Il sert uniquement à montrer
> **le changement d'ordre de grandeur** : on ne parle plus de milliers d'euros mais de
> centaines de milliers, voire de millions.

**Conclusion : 7 MW ne coûteraient pas « à peu près pareil ». Il n'y a aucune raison de le
penser, et plusieurs raisons techniques de penser l'inverse.**

---

## 4. La vraie question : **où se situe la rupture de prix ?**

C'est la question posée au doc 29 §4 (« existe-t-il un palier de puissance sans
renforcement ? ») et jamais traitée, parce que l'offre a été établie exactement à la
puissance demandée.

Il y a nécessairement un seuil entre 2 MW et 7 MW où le renforcement devient obligatoire et
où le prix décroche. **Personne ne le connaît aujourd'hui, et seul Enedis peut le dire.**

### La question exacte à poser à Valérie Martinez

> *« Pour mon affaire RAC-NMP-26-005657, l'offre à 2 000 kW ne comporte aucun renforcement.
> **Jusqu'à quelle puissance pourrais-je aller sans déclencher de renforcement de réseau ?**
> Et quel serait l'ordre de grandeur du coût à 3 MW, 4 MW et 5 MW ?
> Autrement dit : à partir de quelle puissance le coût de raccordement décroche-t-il ? »*

C'est une question courante, et un chargé de projet sait souvent répondre de tête ou après
une consultation rapide des capacités du départ.

---

## 5. Augmenter plus tard : ce que ça coûte vraiment

Autre volet de la question : *« pourrait-on faire une augmentation de puissance plus tard
sans trop de frais ? »*

| | Dimensionner **maintenant** | Augmenter **plus tard** |
|---|---|---|
| Travaux | faits **une seule fois** | tranchée et poste potentiellement **repris** |
| Parts fixes du barème | payées **une fois** | **repayées** sur la nouvelle demande |
| Délais | ceux de l'offre en cours | **nouveau cycle complet** : demande, étude, offre, travaux |
| Capacité réseau | réservée à l'acceptation | 🔴 **rien ne garantit qu'elle soit encore libre** |
| Poste de livraison | dimensionné d'emblée | peut devoir être **refait** s'il est sous-dimensionné |

**Le risque principal n'est pas le prix, c'est la disponibilité.** Le réseau fonctionne au
**premier arrivé, premier servi** : si un autre demandeur préempte le départ COSTRO entre
temps, la montée en puissance devient beaucoup plus coûteuse — ou impossible en HTA.

> 💡 **Point technique à ne pas négliger** : même si le réseau suivait, le **poste de
> livraison** et le **comptage** sont dimensionnés pour une puissance donnée. Les
> surdimensionner un peu dès la construction coûte marginalement peu ; les reprendre
> ensuite coûte cher. **Si une montée en puissance est sérieusement envisagée, c'est le
> génie civil du poste qu'il faut prévoir large, pas la Pracc.**

---

## 6. Faut-il demander plus que 2 MW maintenant ?

### Les arguments pour

- Les travaux ne se font qu'une fois et les parts fixes ne se paient qu'une fois.
- La capacité serait réservée, plutôt que laissée au suivant.
- Un site à 4-5 MW change de catégorie commerciale : il sort du « trop petit » que Datalok
  pointait (doc 33) et devient lisible pour des acteurs plus structurés.

### Les arguments contre

- 🔴 **Il n'y a toujours aucun client.** 2 MW dépassent déjà largement ce que n'importe quel
  client aveyronnais identifié consommerait (50 à 300 kW — doc 33).
- 🔴 **Plus de puissance = plus d'acompte et des travaux plus lourds à réaliser dans les
  12 mois**, sous peine de caducité (doc 35 §4.2). Augmenter la Pracc, c'est alourdir une
  obligation qu'on ne sait pas encore financer.
- 🔴 **Une nouvelle étude prend du temps** et l'offre actuelle expire le **02/03/2027**.
- 🔴 Si un renforcement apparaît, la facture passe de 9 k€ à un montant sans rapport — et
  l'économie du projet change complètement (doc 21 : la survaleur RTB ne couvre pas
  100-300 k€ de raccordement).

### Recommandation

**Poser la question à Enedis ne coûte rien et ne change rien à l'offre en cours. Faites-le
cette semaine.** La réponse — « le renforcement commence à X MW » — est une information de
valeur, que le projet aille au bout ou non.

**Mais ne modifiez pas la demande sans client.** Le dossier souffre d'un problème de
demande, pas d'un problème de puissance. Passer de 2 à 5 MW ne rapprocherait d'aucun
client ; cela alourdirait l'engagement et le compte à rebours de 12 mois.

> 🎯 **Le bon arbitrage** : garder l'offre à 2 MW, **et** obtenir d'Enedis par écrit le
> palier de renforcement. On obtient alors la meilleure phrase commerciale possible, qui est
> à la fois vraie et vérifiable :
>
> *« Le site est raccordable en HTA jusqu'à 7 MW. 2 MW sont chiffrés et offerts par Enedis
> sans aucun renforcement de réseau, pour 9 112 € TTC. Au-delà de X MW, un renforcement
> serait nécessaire. »*
>
> C'est beaucoup plus solide que « 7 MW disponibles » — et ça ne se fera pas démonter en
> rendez-vous.

---

## 7. À retenir

1. **7,03 MW est un plafond réglementaire** (frontière HTA / HTB liée à la distance au poste
   source), **pas une capacité disponible**.
2. **Non, 7 MW ne coûteraient pas le même prix.** Les 9 112 € s'expliquent par 18 ml de câble
   et **zéro renforcement** — pas par un tarif au mégawatt.
3. **Les deux tiers du montant sont des parts fixes** : le prix est peu sensible à la
   puissance **tant qu'aucun ouvrage nouveau n'est requis**. Après, il décroche.
4. **La question utile est : à partir de quelle puissance le renforcement devient-il
   nécessaire ?** À poser à Valérie Martinez, gratuitement et sans engagement.
5. **Augmenter plus tard est possible mais risqué** : nouvelle demande, nouveaux délais,
   parts fixes repayées, et surtout **aucune garantie que la capacité soit encore libre**.
6. **Ne pas modifier la demande tant qu'il n'y a pas de client.** Le problème du dossier est
   la demande, pas la puissance.
