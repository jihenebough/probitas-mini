# Probitas mini — un détecteur de plagiat qu'on peut lire en entier, et qu'on peut mettre à l'épreuve

Version pédagogique : **cinq fichiers Python** (`detecteur.py`, le moteur ; `formes_citation.py`, les normes de
citation ; `style_ia.py`, l'indice de style ; `references.py`, la cohérence des références ; `app.py`, la page
web), deux pages HTML et un dossier `tests/` de 31 textes à faire passer soi-même. Le but n'est pas de rivaliser avec Turnitin,
mais de comprendre, ligne par ligne, comment un détecteur de plagiat travaille, et d'y mettre une idée
d'éthique : distinguer une citation correcte d'une copie, et ne jamais accuser à tort.

![La page de résultat](docs/capture.png)

## Installer et lancer (2 commandes, aucune installation lourde)

```powershell
python -m pip install --user flask pypdf python-docx
python app.py
```

Le navigateur s'ouvre sur http://127.0.0.1:5000. Sous Windows, `lancer.bat` fait les deux.
Python 3.10 ou plus. `pypdf` et `python-docx` servent seulement à lire les PDF et les Word ; le TF-IDF
est écrit à la main dans `detecteur.py`.

Sans page web, dans le terminal :

```powershell
python detecteur.py tests/A01_copie_brute.txt
```

## Le corpus : quatre vrais articles

Les sources comparées sont les fichiers `.txt`, `.pdf` et `.docx` du dossier `corpus/`. Ici, quatre articles en
accès libre sur l'explication visuelle des réseaux de neurones, qui se citent entre eux :

| Fichier | Article |
| --- | --- |
| `Zhou_2016_CAM.pdf` | Zhou et al., *Learning Deep Features for Discriminative Localization*, CVPR 2016 — la carte d'activation de classe d'origine |
| `Ghorbani_2019_interpretation_fragile.pdf` | Ghorbani, Abid, Zou, *Interpretation of Neural Networks Is Fragile*, AAAI 2019 — les explications changent sous une perturbation invisible |
| `Chowdhury_2024_CAPE.pdf` | Chowdhury et al., *CAPE: CAM as a Probabilistic Ensemble*, CVPR 2024 — des contributions comparables entre classes |
| `Zhang_2025_Finer-CAM.pdf` | Zhang et al., *Finer-CAM*, CVPR 2025 — expliquer la différence entre deux classes proches |
| `Etudiant_2025_rapport_precedent.txt` | un rapport de TP fictif de l'étudiant, pour le cas d'auto-plagiat |
| `commun/enonce_du_devoir.txt` | l'énoncé du devoir : texte que tout le monde a le droit de reprendre |

Les références complètes et leur provenance sont dans `corpus/SOURCES.md`. Nommez vos sources `Auteur_Année_titre.ext` : l'outil s'en sert pour vérifier qu'une référence désigne bien
la source d'où vient le passage. Pour tester avec vos textes : ajoutez vos sources dans `corpus/`, déposez le
devoir sur la page.

## Les tests : un dossier `tests/`, une feuille à remplir soi-même

Un détecteur ne se juge pas à ce qu'il contient mais à ce qu'il répond sur des cas connus. Le dossier `tests/`
contient 31 textes d'étudiant construits à partir des quatre articles, et `tests/feuille_de_tests.md` dit, pour
chacun, ce que contient le texte, avec deux colonnes à remplir : ce que l'on observe, et si la réponse de
l'outil est celle qu'un relecteur attentif donnerait. On dépose le fichier sur la page, on lit, on note.

| Famille | Textes |
| --- | --- |
| **A — des fautes** | copie brute · copie retouchée · copie référencée sans guillemets · guillemets sans référence · fausse référence · patchwork de quatre sources · copie collée depuis un lecteur PDF (mots coupés, ligatures perdues) · référence fantôme · auto-plagiat |
| **B — des textes corrects** | texte original · citation correcte en APA, Harvard, MLA, Vancouver, IEEE, note de bas de page, ibid. · reformulation citée · énoncé recopié · titres et bibliographie · formules consacrées · termes techniques · texte indépendant sur le même sujet |
| **C — des maladresses à faire vérifier** | année de citation erronée · normes mélangées · entrées de bibliographie jamais citées · collage de citations |
| **D — les limites** | traduction mot à mot · paraphrase profonde · texte au style de générateur · source absente du corpus |

La feuille propose aussi trois tests sans fichier : déposer un vrai article du corpus contre les trois autres,
copier puis citer un abstract, coller un de ses propres anciens devoirs. La famille B est le cœur éthique du
projet : un détecteur se juge autant sur ce qu'il n'accuse pas que sur ce qu'il attrape. La famille D est son
honnêteté : les limites sont montrées, pas cachées.

## Comment ça marche : lire `detecteur.py` dans l'ordre

| Fonction | Ce qu'elle fait | L'idée |
| --- | --- | --- |
| `nettoyer` | ligatures, mots coupés, espace perdu après un point, retours à la ligne de PDF | un PDF extrait est plein de défauts ; on garde les sauts de ligne qui séparent des entrées de bibliographie |
| `lire_fichier` | texte d'un .txt, .pdf ou .docx | lire avant de comparer |
| `normaliser` | minuscules, sans accents, sans tiret | « Éthique » et « ethique » doivent être le même mot |
| `decouper_mots` | liste de (mot, début, fin) | les positions servent à surligner au caractère près |
| `decouper_phrases` | liste de (début, fin) des phrases, abréviations comprises (« et al. ») | la couche « vocabulaire » compare phrase à phrase |
| `zones_ignorees` | titres, notes de bas de page bibliographiques, bibliographie | on ne juge pas ce qui n'est pas du texte rédigé |
| `passages_identiques` | groupes de 5 mots consécutifs présents dans la source, trous d'un ou deux mots pontés | la copie mot pour mot ; un dictionnaire des groupes de la source rend la recherche instantanée |
| `vecteurs_tfidf` | un poids par mot : fréquence dans la phrase × rareté | « le » ne compte pas, « localizable » compte beaucoup |
| `cosinus` | ressemblance entre deux phrases, de 0 à 1 | au-dessus de 0,75 : copie retouchée (mots changés, vocabulaire gardé) |
| `passages_approximatifs` | compare les suites de 5 lettres d'une phrase aux endroits de la source qui en contiennent le plus | retrouve une phrase même si l'extraction a collé ou abîmé des mots |
| `meta_source` | auteur et année lus dans le nom du fichier source | permet de vérifier une référence |
| `reference_proche` | cherche la référence dans la phrase (citation) ou le paragraphe (reformulation) | une référence en fin de paragraphe couvre la reformulation |
| `categorie` | guillemets ? référence ? la référence désigne-t-elle la source retrouvée ? | une citation correcte n'est pas une faute ; une référence fantaisiste en est une |
| `analyser` | enchaîne tout et compte les mots par catégorie | similarité totale et plagiat potentiel |

Les pourcentages sont des mots couverts divisés par les mots jugés du document. Quand deux sources
couvrent le même mot, il n'est compté qu'une fois, pour la catégorie la plus grave.

## Ce que l'outil ne prend pas pour du plagiat

Un détecteur qui crie « plagiat » dès cinq mots communs est inutilisable. Les règles ci-dessous sont dans
`zones_ignorees`, `charger_corpus`, `passages_identiques`, `reference_proche` et `categorie` :

| Cas | Traitement |
| --- | --- |
| Titres, intertitres (ligne courte sans ponctuation finale) | non jugés (gris) |
| Bibliographie (après un titre « Bibliographie », « Références », « Works cited »…) et notes de bas de page bibliographiques | non jugées (gris) |
| Énoncé du devoir, consignes, définitions imposées : fichiers de `corpus/commun/` | « texte commun autorisé », ni similarité ni plagiat (gris) |
| Formules consacrées (« in this paper we propose », « dans le cadre de ce travail ») : liste `FORMULES` | retirées avant de compter les mots porteurs de sens ; un passage doit en garder au moins 3 |
| Expressions du domaine : groupe de 5 mots présent dans au moins deux sources différentes | un passage court fait seulement de tels groupes n'est pas compté (remarque « expressions courantes ») |
| Passage court (moins de 8 mots) | gardé mais marqué « confiance faible » |
| Mot abîmé par l'extraction d'un PDF (mot coupé, mots collés, ligature, numéro de page au milieu) | textes nettoyés (`nettoyer`), mot abîmé ponté entre deux fragments identiques (`passages_identiques`), couche de secours sur les lettres (`passages_approximatifs`) |
| Citation entre guillemets suivie d'une référence, ou introduite par « Zhou et al. (2016) write that » | citation correcte (vert) |
| Référence en fin de paragraphe couvrant une reformulation | reformulation citée (vert) ; quelques mots repris tels quels dans ce paragraphe restent verts |
| Référence qui ne désigne pas la source retrouvée | signalée (jaune), grâce au nom de fichier `Auteur_Année_titre.ext` |
| Référence numérotée [3], (ibid.), appel de note ¹ | acceptée, vérifiée par la cohérence des références |
| Le document lui-même présent dans le corpus | ignoré |
| Plus de 30 % de citations correctes | remarque : correct, mais un travail n'est pas un collage de citations |

## Deux critères complémentaires

- **Indice de style IA** (`style_ia.py`) : sept mesures locales et visibles (variabilité des longueurs de
  phrases, richesse lexicale, tournures typiques des assistants, connecteurs en tête de phrase, régularité
  des paragraphes, marques personnelles, énumérations ternaires) combinées en un indice de 0 à 100 avec
  un avertissement permanent. Ce n'est pas un détecteur d'IA (aucun n'est fiable : OpenAI a retiré le
  sien en 2023, Liang et al. 2023 ont montré leurs biais) : c'est un indicateur qui ouvre une discussion.
  Sur les tests, `D24_texte_ia.txt` obtient ≈ 81, les autres textes entre 0 et 50.
- **Cohérence des références** (`references.py`) : chaque appel (Auteur, année) ou Auteur (année) doit
  avoir son entrée en bibliographie (sinon référence fantôme), chaque entrée doit être appelée (sinon
  entrée jamais citée), un appel [n] doit renvoyer à une entrée existante, une note ¹ à sa note de bas de
  page, et des appels sans aucune bibliographie sont signalés. Voir les tests A08, C18, C19, C20.

## Les normes de citation reconnues (`formes_citation.py`)

| Norme | Appels reconnus dans le texte | Tests |
| --- | --- | --- |
| APA, Harvard, Chicago auteur-date, ISO 690 | (Zhou et al., 2016, p. 1) · Zhou et al. (2016) · (ZHOU, 2016) · [Zhou, 2016] · (Zhou & Khosla, 2016) · (Zhou, 2016 ; Ghorbani, 2019) | B11a, B11b |
| MLA (auteur-page) | (Zhang et al. 9611) · (Zhou 2922) | B11c |
| Vancouver, IEEE, ISO numérique | [1] · [1, 3] · [1-3] · (1) si la bibliographie est numérotée | B11d, B11e |
| Notes de bas de page | classes »¹ · classes^1, avec la note « 1. Zhang, Z. et al., … » | B11f |
| Renvois | (ibid.) · (ibid., p. 4) · (op. cit.) · (id.) · (loc. cit.) | B11g |

Guillemets reconnus : « … », “ … ”, „ … “ et " … ". Un appel doit être dans la phrase de la citation
(ou juste après le guillemet fermant) ; pour une reformulation, n'importe où dans le paragraphe.
« (Figure 3) », « (1) les risques, (2) les coûts » ne sont pas pris pour des références.

## Les catégories

| Guillemets | Référence dans la phrase (citation) ou le paragraphe (reformulation) | Catégorie | Couleur | Compte dans le plagiat |
| --- | --- | --- | --- | --- |
| oui | oui | citation correcte | vert | non |
| non | oui | copie référencée sans guillemets | jaune | oui |
| oui | non | guillemets sans référence | jaune | oui |
| — | oui, mais ni l'auteur ni l'année du fichier source | référence qui ne désigne pas la source | jaune | oui |
| non | non | copie non citée | rose | oui |
| — | non | copie retouchée (vocabulaire presque identique) | jaune | oui |
| — | oui | reformulation citée | vert | non |
| — | — | texte commun autorisé, titres, notes, bibliographie | gris | non (ni dans la similarité) |

Deux chiffres sont affichés parce qu'ils répondent à deux questions : la **similarité totale**
(tout ce qui ressemble à une source, citations comprises) est le chiffre des outils classiques ;
le **plagiat potentiel** retire les citations correctes. Les passages de moins de 8 mots sont marqués
« confiance faible » : cinq mots identiques peuvent être une coïncidence, vingt jamais.

## Ce qui est volontairement laissé de côté (famille D des tests)

- **La traduction et la paraphrase profonde** (D22, D23) : il faut un modèle de langue (Sentence-BERT
  multilingue) qui compare le sens des phrases ; c'est lourd (500 Mo) et ce n'est plus lisible en une demi-heure.
- **La détection de texte généré** (D24) : aucun détecteur n'est fiable ; l'indice de style est un indicateur
  affiché avec son avertissement, jamais une preuve.
- **Les sources absentes du corpus** (D25) : seules les sources du dossier `corpus/` sont comparées ; un 0 %
  n'est pas une preuve d'originalité. Ajouter Wikipédia demande une trentaine de lignes avec son API.
- **Le winnowing** : les vrais outils ne gardent qu'une empreinte sur quatre pour économiser la mémoire ; ici
  on garde tous les groupes de mots, c'est plus simple et le résultat est le même sur des textes de quelques pages.
- **Une référence rédigée sans parenthèses** (« comme l'explique Zhou dans son article de 2016 ») n'est pas
  reconnue ; une source dont le nom de fichier n'indique ni auteur ni année ne permet aucune vérification.

## Pour aller plus loin, par ordre de difficulté

1. Écrire un nouveau test : un fichier dans `tests/`, une ligne dans la feuille de tests.
2. Reconnaître les références rédigées sans parenthèses.
3. Interroger Wikipédia : envoyer les mots rares d'une phrase à l'API de recherche, télécharger
   l'article, l'ajouter aux sources.
4. Comparer le sens des phrases avec un modèle multilingue, pour la traduction et la paraphrase.
