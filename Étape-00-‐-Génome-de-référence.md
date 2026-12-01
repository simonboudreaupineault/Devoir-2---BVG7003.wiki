# Étape 0 : préparation du génome de référence

Le génome de référence est nécessaire à l'alignement (étape 6), à l'appel de variants (étape 8) et à l'annotation (étape 10). Cette étape vérifie que le génome est présent et crée ses index s'ils manquent.

- **Outils :** samtools, bwa
- **Entrée :** `data/refgenome/` (un seul génome au format FASTA : `.fa`, `.fasta` ou `.fna`)
- **Sorties :** dans `data/refgenome/`, l'index `.fai` et l'index BWA (`.amb`, `.ann`, `.bwt`, `.pac`, `.sa`), seulement s'ils sont absents
- **Journaux :** `logs/00_refgenome/`

## Actions
1. **Recherche du génome.** Le script cherche un seul fichier `.fa`, `.fasta` ou `.fna` dans `data/refgenome/`.
2. **Index `.fai`** (`samtools faidx`). Il permet à bcftools d'accéder rapidement à une région du génome lors de l'appel de variants.
3. **Index BWA** (`bwa index`). Il est requis pour l'alignement. S'il manque un seul des cinq fichiers, l'index complet est recréé.

Si le dossier contient déjà le FASTA et tous ses index, comme le dossier `refgenome` fourni pour le cours, rien n'est recréé et l'étape ne prend qu'un instant. Sinon, `bwa index` prend environ 12 minutes pour le génome du soya (*Glycine max* v2.0, environ 1 Gb).

## Journaux
| Fichier | Contenu |
|---|---|
| `faidx.log` | Sortie de `samtools faidx` (créé seulement si le `.fai` manquait) |
| `bwa_index.log` | Sortie de `bwa index` (créé seulement si l'index BWA manquait) |

## Erreurs possibles
| Message | Cause et solution |
|---|---|
| `ERREUR : aucun génome de référence (.fa, .fasta, .fna) dans ...` | Le dossier `data/refgenome/` est vide, ou le génome n'a pas l'extension `.fa`, `.fasta` ou `.fna`. Y copier le contenu du dossier `refgenome` fourni pour le cours. |
| `ERREUR : plusieurs génomes de référence dans ..., un seul est attendu` | Le dossier contient plusieurs fichiers FASTA. N'en garder qu'un. |
| `bwa index` interrompu (voir `bwa_index.log`) | Manque de mémoire ou d'espace disque. Libérer de l'espace et relancer : l'index sera recréé au complet. |