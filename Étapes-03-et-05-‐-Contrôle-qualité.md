# Étapes 3 et 5 : contrôle de qualité (FastQC, MultiQC)
FastQC évalue la qualité de chaque échantillon : qualité des bases le long des lectures, contenu en GC, longueur des lectures, séquences surreprésentées et présence d'adaptateurs. MultiQC regroupe tous ces rapports en un seul fichier HTML, pour comparer les échantillons d'un coup d'œil.

Le contrôle est fait deux fois :
- **avant** cutadapt (étape 3), pour voir ce qu'il faut nettoyer ;
- **après** cutadapt (étape 5), pour vérifier que le nettoyage a fonctionné.

**Outils :** FastQC, MultiQC\
**Entrées :** étape 3, FASTQ convertis (`results/02_phred33/`) ; étape 5, FASTQ nettoyés (`results/04_cutadapt/`)\
**Sorties :**
- `results/03_preqc/multiqc_preqc.html` (avant nettoyage)
- `results/05_postqc/multiqc_postqc.html` (après nettoyage, avec les statistiques de cutadapt)
- un rapport FastQC (`*_fastqc.html`) par échantillon dans chaque dossier

**Journaux :** `logs/03_preqc/` et `logs/05_postqc/` (un journal FastQC par échantillon, plus `multiqc.log`)

## Avertissements normaux pour des données GBS
Certains modules de FastQC sont signalés en échec (rouge) ou en avertissement (orange) alors que les données sont correctes :
- **Per base sequence content** : toutes les lectures commencent par le site de coupure de l'enzyme de restriction. Les premières bases sont donc identiques partout.
- **Sequence duplication levels** et **Overrepresented sequences** : en GBS, toutes les lectures d'un même locus commencent au même site de restriction et sont souvent identiques. Ce ne sont pas des doublons de PCR.
- **Per sequence GC content** : la distribution n'a pas la forme attendue pour un génome entier, car seuls certains loci sont séquencés.

Après nettoyage (étape 5), on s'attend surtout à ce que l'adaptateur ait disparu (*Adapter content*) et qu'il n'y ait plus de lectures de moins de 50 pb (*Sequence length distribution*).

## Erreurs possibles
| Symptôme | Cause et solution |
|---|---|
| `Unable to locate a Java Runtime` | FastQC a besoin de Java, installé par l'environnement conda. Activer `devoir2`. |
| Échec de FastQC sur un échantillon | Fichier vide ou mal formé. Lire `logs/03_preqc/<ECHANTILLON>.log`. |
| Rapport MultiQC absent ou incomplet | Lire `multiqc.log` dans le dossier de journaux de l'étape. |
