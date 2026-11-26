# TE 2
# Méthode d’accès aux données
## Le Modèle Vectoriel
###### Truc important selon les slides
![alt text](image-36.png)

**Problème : le modèle boolean produit trop peu (0) ou beaucoup trop (des milliers) de résultats.** 🥀🥀🥀
Aussi glère de faire des truc continue avec : classement, plus proche de, etc...

#### Coefficient Jaccard
$JACCARD(A,B) = |A \cap B| / |A \cup B|$
en gros, c'est un score donner entre la requet et les document

mais du coup, vue que ça utiliser de l'algre d'ensemble et que $2A = A$ bah :
- tien pas compt de la fréquence d'apparition
- y a pas de différence entre des termes spécifiques vs termes générique (genre "le" compte autant que "poisson" par exemple)

mais c'est simple a normalisé, donc nice i guess 👍

c'est une représentation dite : **Modèle de sac de mots**
en gros, ensemble de mots sans ordre du coup :
- (a)"Test un Prout" → ["Test","un","Prout]
- (b)"Prout un Test" → ["Test","un","Prout]
a = b

##### Fréquence de terme : $tf_{t,d}$
fréquence du therme $t$ dans le document $d$

Pour l'utiliser ?

**Fréquence brut** c'est de la merde, genre 10 fois le therme au bole dans un doc ne devrait pas influer ça pertitence

###### Pondération par Log-frequency
du coup on pondère comme 🗿
![alt text](image-19.png)

###### Limitation
utiliser seulement $tf$ ça permette toujour pas de faire la diff entre les terme random et les sujets ("le" vs "poisson")


##### Fréquence documentaire $df$ et poids $idf$
$df_t$ = nombre de docuement $d$ qui contienne $t$
- $df_t$ élevé = terme surpment général ("le", "la", "un",...)
- $df_t$ bas = sujet ou terme spécifique

![alt text](image-20.png)


###### Pondération tf-idf ($tf \times idf$)
tf-idf = poids td x poids idf
![alt text](image-21.png)

![alt text](image-22.png)


### Score V1
$Score(q,d) = \sum_{q\in \cap d} (tf \times idf)_{t,d}$
- **Problème :** score favorise les docuements longs (+ de terme)
- faut normalisé

### Documents comme vecteurs / Requêtes comme vecteurs
dans un espace vectoriel de dimention $|V|$ pour un vocabulaire $V$

Un document c'est just un vecteur composé de poids pour chaque mots $\vec{d} = (p_1,p_2,..., p_{|V|})$

les poids c'est du $tf\times idf$

et une REQ c'est aussi un vecteur $\vec{q} = (poids)$

l'idée c'est de classé les doc par rapport a leur proximité avec la REQ
- Proximité : similarité des vecteurs
- Proximité : contraire de distance


*🤓☝️ erm actually :* distance = $d(\vec{q},\vec{d}) = \sqrt{\sum_{i=1}^{|V|} (q_i - d_i)²}$

*peak HEIG-VD* 🗿🗿🗿🗿🗿🗿
![alt text](image-23.png)

**euclidienne = bad ???**
(bas on mesure proximiter, du coup cas euclidienne, la fréquence vas compter et du coup 🥀🥀🥀)

du coup on utilise les angles (qui le crue)

*encore plus de banger*
![alt text](image-24.png)

*jsp si elle voudras de devlopement donc dans le doute*
![alt text](image-25.png)

###### Exemple
![alt text](image-26.png)
![alt text](image-27.png)


#### Notation SMART
notation jump scare
![alt text](image-28.png)
*me when the screen shoot tool is really complex*

#### Schémas de pondération $tf \times idf$
ltc = tf logarithmique (l), idf (t), normalisation cosinus (c)

on utilise pas la meme pondérations suivant la donné
- Document : $tf$ logaritmique, **pas** $idf$ et cosinus normalisé **($lnc$)**
- Requête : $tf$ logaritmique, $idf$ et cosinus normalisé **($ltc$)**

schéma = $lnc.ltc$

###### Exo
![alt text](image-29.png)
étape 1 : Vecteur de document $\vec{d_j} = (...)$


étape 2 : Vecteur de requête $\vec{q_j} = (...)$

étape 3 : Check la proximité



#### Implémentation
###### Naïve
Crée un vecteur $tf \times idf$ pour le doc $d_j$
Convertir la REQ en $tf \times idf$

Pour chaque $d_j$ on check la proximité et on class par score (score = proximité)

Retourné le doc avec le meilleur score

compléxité = $O(|V|*D)$, $|V|$ et $D$ sont souvent très large donc 🥀 🥀 🥀

##### Pratique 🗿
on sait que le truc qui nous interes c'est les mots clef, du coup on veut trier les doc par rapport a ça (on vas utiliser un index inversé)

rappel : index inversé
l'idée c'est genre on map les value au doc plus tot que le doc au value
```
"crêpes" | {farine, œuf, lait}
"génoise" | {œuf, sucre, farine}
```
devien
```
"farine" | {crêpes, génoise}
"œuf" | {crêpes, génoise}
"lait" | {crêpes}
...
```

1) **Prétraitement**
   on implémente : Tokenisation, Suppression de mots vides (genre "le", "une", tous ça), stemming

   **entré sortie** : doc normal → doc reduit au truc important (tokens)
2) **Indexation**
    **entré sortie** : Tokens du doc → Index inversé
    ça vas devenir un B-tree ou une hash map
    On veux pour chaque entré:
     - list de doc où le terme apparait ($tf$)
     - nombre de doc qui le contien ($idf$)

![alt text](image-30.png)
![alt text](image-31.png)

3) **Recherche**
   - **utilisé l'index inversé** pour chopé les doc avec au moins un mot de la requête
   - **Calculer la similarité de manière incrémentale** : on traite les termes de la requête un par un et, pour chacun, on ajoute sa contribution au score cosinus de chaque document de sa liste de postings.
   - **Pour accumuler un score total** : Pour chaque doc traiter, on le stocks dans un hashmap où l'ID du doc est la clef et le score cumulé est la valeur
    **entré sortie** : Requête et index inversé → Valeurs de similarité entre la requête et les documents
4) **Classement**
   On chope les enrrées la hashmap, on les trie selon leur similarité cosinus et on envoie les doc par ordre décroissants de pertience
    **entré sortie** : Valeurs de similarité entre la requête et les documents → Liste des documents classés par ordre décroissant de pertinence

![alt text](image-32.png)

###### Accumulation de score terme-par-terme
L’algorithme d'avant calcule les scores du document en ajoutant des
contributions des termes de requête, un terme à la fois. Ce processus est connu sous le
nom de term-at-a-time scoring.
-  Le tableau Scores contient les scores finaux pour chacun des documents.
- Le tableau Length contient les longueurs (facteurs de normalisation) pour chacun des
documents
- La boucle la plus externe commençant l’étape 3 répète la mise à jour des scores, en
itérant sur chaque terme de requête à tour de rôle.

#### Limites du modèle vectoriel
![alt text](image-33.png)
![alt text](image-34.png)

#### Avantages du modèle vectoriel
![alt text](image-35.png)
