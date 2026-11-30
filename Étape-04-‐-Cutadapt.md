# Étape 4 : nettoyage des lectures (cutadapt)

Retirer de chaque lecture ce qui ne vient pas du génome (adaptateur) et les bases peu fiables, puis éliminer les lectures trop courtes pour être alignées sans ambiguïté.

- **Outil :** cutadapt
- **Entrée :** `results/02_phred33/<ECHANTILLON>.fq`
***

- **Sorties :**
- `results/04_cutadapt/<ECHANTILLON>.fq` (lectures nettoyées)
- `results/04_cutadapt/rejetes/` (échantillons retirés, s'il y en a)

**Journaux :** `logs/04_cutadapt/`

## Actions et seuils
Commande : `cutadapt -a AGATCGGAA -q 20 -m 50`

| Option | Paramètre | Défaut | Justification |
|---|---|---|---|
| `-a` | `ADAP` | `AGATCGGAA` | Début de l'adaptateur 3'. Quand le fragment est plus court que la lecture, le séquenceur lit l'adaptateur, qui doit être retiré. |
| `-q` | `QUAL` | `20` | Les bases de qualité inférieure à 20 (plus d'une erreur sur 100) sont retirées de l'extrémité 3'. |
| `-m` | `MINLEN` | `50` | Les lectures de moins de 50 pb après nettoyage sont éliminées : trop courtes, elles s'aligneraient à plusieurs endroits du génome. |

## Journaux
| Fichier | Contenu |
|---|---|
| `<ECHANTILLON>.log` | Rapport de cutadapt : lectures traitées, lectures avec adaptateur, lectures trop courtes, bases retirées |
| `lectures_par_echantillon.tsv` | Nombre de lectures conservées par échantillon |
| `echantillons_retires.txt` | Échantillons retirés (vide si aucun) |

## Résultat sur le jeu test
| | Lectures |
|---|---|
| Traitées | 108 289 |
| Avec adaptateur | 64 046 (59 %) |
| Trop courtes (< 50 pb) | 11 088 (10 %) |
| Conservées | 97 201 (90 %) |

Moyenne : 2 025 lectures par échantillon. Seuil de retrait : 202. Aucun échantillon retiré.

## Avertissements possibles
| Avertissement | Explication |
|---|---|
| `The adapter is preceded by 'G' extremely often. The provided adapter sequence could be incomplete at its 5' end.` | Apparaît pour chaque échantillon du jeu test. cutadapt signale que la base juste avant l'adaptateur est presque toujours la même, ce qui suggère que l'adaptateur réel est un peu plus long. L'adaptateur est quand même bien retiré (59 % des lectures). On peut l'ignorer, ou fournir une séquence plus longue avec `ADAP`. |
| `One or more of your adapter sequences may be incomplete.` | Rappel du même avertissement, à la fin du rapport. |
| Beaucoup d'échantillons dans `echantillons_retires.txt` | Séquençage très déséquilibré entre échantillons. Baisser `MIN_READS_FRAC` pour en garder plus (`MIN_READS_FRAC=0` désactive le retrait). |
