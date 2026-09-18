# 34 — APS Enedis du 17/09 et ouverture Tenergie

> Point d'étape du **18 septembre 2026**. Deux événements majeurs : la **visite Enedis du
> 17/09** a produit un avant-projet sommaire (APS) **beaucoup plus favorable que prévu**, et
> un **intérêt réel s'est manifesté chez Tenergie** — ce qui rend le conflit d'intérêts
> concret et demande un traitement immédiat.
>
> Source : dossier Drive du projet (accès confirmé), documents du 15 au 18/09/2026.

---

## 1. Inventaire du Drive

| Document | Date | Contenu |
|---|---|---|
| **Retour qualif CP APS.docx** | 17/09/2026 | ⭐ **L'APS Enedis** — extrait cadastral, plan 1/2 000 et prescriptions techniques |
| **Plan de masse - poste 2 MW ...pdf** + version Slides v2 | 15/09/2026 | Document de travail préparé pour la visite : implantation du poste, spécification transfo |
| **demande de mise sous tension.pdf** | 17/09/2026 | Formulaire Enedis vierge (Enedis-PRO-RES_19E, annexe 3) — **étape aval**, pour la mise en service du poste une fois construit, avec attestation CONSUEL |
| HANDOFF-DC-Rodez-2026-08-27.pdf | 27/08/2026 | le hand-off précédent |
| 0. Archives | — | dossier |

---

## 2. ⭐ L'APS Enedis — le risque principal du dossier vient de tomber

**Référence : RAC-NMP-26-005657 · édité le 17/09/2026 · interlocutrice : GABRIEL Sophie**

### Les prescriptions, mot pour mot

> *« Création de 2 boîtes de jonctions HTA 150/150. Faire 2 × 18 m de HTA 150² pour
> raccorder un C2 de 2 000 kVA. L'armoire privée HTA doit être en domaine privé mais
> accessible depuis le domaine public. »*

### Pourquoi c'est une très bonne nouvelle

| Point | Ce qu'on croyait | Ce que dit l'APS |
|---|---|---|
| **Longueur d'extension** | ~260 m *(distance relevée sur la carte Enedis)* | **2 × 18 m, soit ~36 m** — le réseau HTA passe pratiquement en limite de propriété |
| **Renforcement de ligne** | 🔴 **le risque principal** identifié au doc 29 | **Non mentionné.** L'APS se limite à 2 boîtes de jonction et 36 m de câble |
| **Puissance** | 2 MW demandés, à confirmer | ✅ **2 000 kVA confirmés** par Enedis |
| **Architecture** | antenne ou bouclage ? *(question 6 du doc 29)* | ⭐ **deux boîtes de jonction = insertion en coupure d'artère** — donc une **alimentation bouclée**, pas une antenne en cul-de-sac |

> 🎯 **Deux enseignements qui valent cher.**
>
> **Un : le scénario défavorable ne s'est pas produit.** Le doc 29 identifiait le
> renforcement comme le risque susceptible de tuer le projet (100-300 k€). L'APS ne le
> mentionne pas. **La partie réseau du raccordement s'annonce modeste.**
>
> **Deux : l'insertion en coupure d'artère est un cadeau.** Un data center veut une
> alimentation bouclée pour la résilience, et c'est en général un surcoût qu'on négocie.
> Ici, la topologie du réseau l'offre nativement. **C'est un argument commercial à utiliser
> auprès de tout exploitant.**

### Ce qui reste à chiffrer

Attention à ne pas conclure trop vite : **le réseau est bon marché, mais la PTF ne couvre
pas tout.** Le gros du coût côté client reste :

- le **poste de livraison HTA** (cellules + comptage) — à confirmer s'il est inclus dans la
  proposition Enedis ou à faire réaliser ;
- le **local transformateur**, la **dalle** et le **génie civil** ;
- la **tranchée** privée entre la limite de propriété et le poste.

### Le point « C2 » — à faire préciser

Enedis qualifie le site de **« C2 de 2 000 kVA »**. C'est un segment de client raccordé en
HTA. **Je ne suis pas certain de la portée exacte de cette classification** dans la
segmentation Enedis, et elle n'est pas neutre : la classe conditionne l'option tarifaire
d'acheminement (TURPE), donc une part significative des coûts d'exploitation futurs.

> **Question à poser à Sophie Gabriel** : *« Pourquoi C2 plutôt que C1 ? Pour un data center
> à profil plat 24/7, quelle option d'acheminement serait la plus adaptée, et le choix est-il
> réversible ? »* Un profil de charge plat relève normalement de la « longue utilisation »,
> qui a un coût au kWh plus faible. **Sur 2 MW en base, l'écart annuel se compte en dizaines
> de milliers d'euros.**

---

## 3. Le plan de masse et les contraintes d'implantation

Le document de travail préparé pour la visite cadre le projet en **data center conteneurisé**
(3 conteneurs + TGBT), avec le hangar existant conservé.

### Les contraintes posées par Enedis

| Contrainte | Conséquence |
|---|---|
| **Armoire HTA en domaine privé, accessible depuis le domaine public** | poste **en limite de propriété**, porte ouvrant sur la rue, accès permanent au personnel Enedis **sans franchir de zone privative fermée** |
| Livraison par camion-grue | aire de manœuvre à préserver depuis la rue de la Ferronnerie |
| Transformateur 2 000 kVA sec | local ventilé, **20 à 25 kW de pertes thermiques** à évacuer · emprise ~3,6 m² · **6,2 à 6,8 t** → dalle à dimensionner |
| Dégagement de maintenance | 1,00 m sur les 4 faces |

### ⚠️ Un point d'urbanisme à ne pas rater

Le document mentionne lui-même : **« autorisation d'urbanisme à déposer pour le poste
(déclaration préalable) »**.

C'est une nuance importante par rapport au doc 29 : **aucun permis de construire n'est requis
pour le bâtiment** (on réutilise l'existant), mais **le poste de livraison est une
construction nouvelle** et relève probablement d'une **déclaration préalable**. C'est léger
— un mois d'instruction — mais il faut l'anticiper, et Enedis peut l'exiger avant travaux.

> **Note sur le transformateur** : le doc 29 recommandait de ne pas en acheter, ni le faire
> chiffrer — cela reste vrai pour l'**achat**. En revanche, **l'avoir spécifié pour le plan
> de masse était utile** : Enedis avait besoin de la géométrie et des charges pour valider
> l'implantation. La spécification sert le dossier ; l'acquisition reste hors périmètre.

---

## 4. La PTF — ce qui arrive et comment la traiter

Enedis a lancé la **demande de devis**. La **proposition technique et financière** est
annoncée sous **un mois**, soit **mi-octobre 2026**.

### À faire à réception

| Étape | Point de vigilance |
|---|---|
| **Relancer si rien au 17/10** | contacter Sophie Gabriel avec la référence RAC-NMP-26-005657 |
| **Ne pas accepter immédiatement** | l'acceptation **engage** : signature + acompte, et c'est ce qui **réserve la capacité** |
| **Vérifier le périmètre** | le poste de livraison est-il inclus ? Le génie civil ? |
| ⭐ **Vérifier la transférabilité** | *« la PTF et le raccordement sont-ils transférables à un repreneur de la parcelle ? »* — **si non, tout le modèle de revente s'effondre** |
| **Noter la validité** | 3 mois en général — au-delà, elle tombe |
| **Mutualiser les tranchées** | les travaux d'assainissement obligatoires (21,7 k€) ouvrent aussi des tranchées : une coordination peut faire baisser les deux factures |

---

## 5. ⭐⭐ Tenergie — le point le plus délicat du dossier

### 5.1 Ce qui s'est passé

Échange avec la **cheffe de projet en charge des data centers chez Tenergie**. Intérêt
**immédiat et réel** pour le travail réalisé, **y compris l'hypothèse d'un achat de la
parcelle**. Charles n'a volontairement **pas livré tous les tenants et aboutissants**.

**Le risque qu'il identifie, et il a raison** : son père vend, des acquéreurs sont
intéressés, la parcelle peut partir — et Tenergie découvrirait alors que le projet est mort,
d'où malentendu et déception.

### 5.2 Le conflit d'intérêts n'est plus théorique — il est actif

C'est le point le plus important de ce document.

À partir du moment où **l'employeur envisage d'acheter un actif détenu par la famille du
salarié, sur un dossier que ce salarié a lui-même monté**, on est dans une opération entre
parties liées. **Ce n'est ni illégal ni anormal** — cela se pratique couramment. Mais la
règle est absolue :

> ### 🔴 La déclaration doit précéder la négociation, pas la suivre.
>
> Déclaré **avant**, c'est une contribution : un salarié apporte une opportunité à son
> employeur, en toute transparence.
> Découvert **après**, c'est un soupçon d'enrichissement personnel — et la démonstration de
> bonne foi devient impossible à faire.

**À faire avant tout échange commercial**, par écrit (un e-mail suffit, il fait date) au
manager, à la cheffe de projet et si possible à la direction ou aux RH :

1. **La nature du lien** : la parcelle appartient à la SCI de son père, dont il n'est pas
   associé — à vérifier et à préciser.
2. **L'origine du travail** : développé sur son temps personnel, à partir de sources
   publiques. ⭐ **Le dépôt Git en est la preuve datée** — l'historique des commits établit
   qui a produit quoi et quand. C'est un atout, il faut savoir qu'on l'a.
3. **Son retrait de l'instruction côté Tenergie** : il ne participe ni à l'évaluation, ni à
   la décision, ni à la négociation du prix.
4. **Le contact direct** : Tenergie traite avec Jacques Delbès, propriétaire.

⚠️ **Deux vérifications à faire dans son contrat de travail** : l'existence d'une **clause
d'exclusivité** et la portée de l'**obligation de loyauté**. Développer à titre personnel un
projet dans un domaine adjacent à celui de l'employeur — qui a par ailleurs une JV data
center — peut poser question. **Apporter le projet à Tenergie transforme précisément ce
risque en contribution** : c'est un argument de plus pour déclarer vite.

### 5.3 Les trois issues possibles — et la seule qui soit propre

Charles doit **décider maintenant ce qu'il veut**, parce que cela commande tout son
comportement de la semaine prochaine.

| Issue | Ce qu'il y gagne | Verdict |
|---|---|---|
| **(a) La famille vend à Tenergie à un bon prix** | rien personnellement ; son père y gagne | 🟢 **propre** |
| **(b) Il perçoit une commission, un honoraire de développement ou une marge** | de l'argent | 🔴 **piège.** En tant que salarié, presque intenable : c'est exactement ce qu'un conflit d'intérêts interdit. Cela rendrait suspecte chaque décision qu'il a prise depuis août |
| **(c) Il en tire du capital professionnel** — il a apporté un projet, et il devient celui qui le développe | un actif de carrière, une légitimité, un périmètre | 🟢 **la plus solide, et de loin la plus valorisable dans le temps** |

> **Dis-le clairement : (b) est à écarter.** Pas pour des raisons morales abstraites, mais
> parce que c'est le seul scénario où il perd sur les deux tableaux — sa position chez
> Tenergie **et** la confiance de son père. **(a) et (c) sont cumulables** : la famille vend
> bien, et lui gagne un projet à porter. C'est le meilleur résultat atteignable, et il faut
> le viser explicitement.

### 5.4 Le risque miroir, qu'il n'a pas mentionné

Il s'inquiète de décevoir Tenergie. **Le risque symétrique est plus grave** : décevoir son
père.

Si son père **refuse une offre BTP concrète** sur la foi d'un « Tenergie est intéressé », et
que Tenergie ne conclut pas, il perd une vente réelle pour une hypothèse. **Et c'est Charles
qui en portera la responsabilité** — dans une relation où sa crédibilité est l'actif le plus
précieux du dossier (doc 27).

**Règle de conduite** : ne jamais présenter à son père autre chose que ce qui existe
réellement.

| Ce que c'est | Ce que ce n'est pas |
|---|---|
| L'intérêt d'une cheffe de projet | une offre |
| Une piste à instruire | un engagement de Tenergie |
| Un acheteur possible de plus | une raison de refuser une offre ferme |

**Formulation juste, à son père** : *« Une entreprise du secteur s'est montrée intéressée.
Ce n'est pas une offre, et ça peut ne rien donner. Si tu as une offre ferme du BTP, ne la
refuse pas pour ça — dis-moi juste son montant, que je sache à quoi on se compare. »*

Cela a un mérite supplémentaire : **c'est la formulation qui a le plus de chances d'obtenir
enfin le montant de l'offre BTP**, toujours inconnu depuis le début du projet.

### 5.5 Comment jouer la semaine prochaine

L'instinct de Charles est bon, mais **le cadrage doit être inversé**. Il veut faire comprendre
qu'il y a un risque que le projet ne se fasse pas. En réalité, **ce risque est son meilleur
levier** : c'est ce qui force une décision rapide, dans un sens ou dans l'autre.

**Ne pas minimiser la contrainte de temps — la mettre au centre.**

Les quatre choses à dire à la cheffe de projet, dans cet ordre :

1. **La transparence d'abord** : *« Avant d'aller plus loin, il faut que tu saches que la
   parcelle appartient à la SCI de mon père. J'ai développé ce dossier sur mon temps
   personnel. Je déclare la situation par écrit, et je me retire de toute évaluation côté
   Tenergie. »*
2. **Le fait dur** : *« Le bien est en vente, il y a des acquéreurs intéressés côté BTP. Je
   ne peux pas le geler. »*
3. **La demande précise** : *« De quoi as-tu besoin, et sous quel délai, pour savoir si
   Tenergie se positionne ? Si la réponse est non, dis-le-moi vite — c'est une réponse
   utile. »*
4. **Le passage de relais** : *« Si l'intérêt est réel, c'est avec mon père qu'il faut
   parler. C'est sa parcelle, et c'est lui qui décide. »*

> 🎯 **Ce qu'il doit rapporter de cet échange : une date et un critère.** Pas un
> enthousiasme. *« Il nous faut la PTF et un business plan pour passer en comité, et on peut
> se prononcer avant fin novembre »* est exploitable. *« C'est très intéressant, on regarde »*
> ne l'est pas.

### 5.6 Ce que l'intérêt de Tenergie résout — et ce qu'il ne résout pas

**Résolu** : les deux questions qui bloquaient le dossier depuis un mois.

- **« Qui finance le raccordement ? »** — un acteur industriel capable de le porter.
- **« Où est la demande ? »** — Tenergie a une **JV data center** ; la demande ne viendrait
  plus des clients aveyronnais mais du modèle conteneurisé. **Le pivot « demande locale » du
  doc 33 devient secondaire si Tenergie avance** — mais il faut le garder vivant comme plan B.

**Non résolu** : la valeur. Et un point de vigilance issu du doc 16 — l'analyse du BP de la
JV avait montré une répartition de valeur nettement favorable au partenaire, et un TRI réel
côté Tenergie de 25,3 % au lieu des 34,1 % affichés. **Ce n'est pas le problème de Charles
dans cette opération**, mais cela indique qu'un projet data center chez Tenergie sera
instruit avec exigence — donc que la qualité du dossier compte.

---

## 6. Actions

### Immédiat — cette semaine
- [ ] 🔴 **Déclarer le conflit d'intérêts par écrit** — avant tout échange commercial (§5.2)
- [ ] Vérifier dans son **contrat de travail** : clause d'exclusivité, obligation de loyauté
- [ ] **Décider ce qu'il veut** : viser (a) + (c), écarter (b) (§5.3)
- [ ] Préparer l'échange avec la cheffe de projet selon le §5.5 — **objectif : une date et un
      critère**
- [ ] Demander à son père **le montant de l'offre BTP**, avec la formulation du §5.4

### Sur le raccordement
- [ ] Poser à **Sophie Gabriel** la question **C1 / C2** et de l'option d'acheminement (§2)
- [ ] Demander par écrit si la **PTF est transférable** à un repreneur
- [ ] **Relancer le 17/10** si la PTF n'est pas arrivée
- [ ] Anticiper la **déclaration préalable** pour le poste de livraison
- [ ] Explorer la **mutualisation des tranchées** avec les travaux d'assainissement

### À maintenir en parallèle — le plan B
- [ ] **CCI Aveyron** et **Rodez Agglomération** — la demande locale reste le plan B, et
      elle reste gratuite à tester (doc 33)
- [ ] E-mails **DATALLIANCE** et **CBRE** — toujours pas envoyés, toujours utiles pour la
      référence de valeur
- [ ] **PRM** — facture d'électricité auprès de Frédéric Legrux

---

## 7. Ce que ce point d'étape change

| Sujet | Avant | Après |
|---|---|---|
| **Coût du raccordement réseau** | risque de renforcement 100-300 k€ | 🟢 **2 × 18 m de câble + 2 boîtes de jonction** — le scénario noir est écarté |
| **Architecture électrique** | antenne ou bouclage, inconnu | 🟢 **coupure d'artère** — alimentation bouclée, argument de résilience gratuit |
| **Puissance** | 2 MW demandés | ✅ **2 000 kVA validés** par Enedis |
| **Urbanisme** | aucune autorisation | 🟡 **déclaration préalable** probable pour le poste |
| **Qui finance le raccordement ?** | ouverte depuis 4 semaines | 🟢 **une réponse possible : Tenergie** |
| **D'où vient la demande ?** | locale (doc 33) | 🟡 **deux voies** : Tenergie (JV data center) ou clients aveyronnais |
| **Conflit d'intérêts** | théorique | 🔴 **actif — à déclarer immédiatement** |
| Montant de l'offre BTP | inconnu | 🔴 **toujours inconnu** — seul vrai point de comparaison |
