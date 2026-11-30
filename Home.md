# Wiki du pipeline d'appel de variants (BVG-7003)

Ce wiki décrit, étape par étape, le fonctionnement du script `scripts/variant_calling.sh` : ce que fait chaque étape, les seuils utilisés et leur justification, les fichiers produits, les journaux à consulter et les erreurs ou avertissements possibles.

Pour l'installation et le lancement, voir le [README](https://github.com/simonboudreaupineault/Devoir-2---BVG7003#readme).

## Pages
- Étape 0 : [[Préparation du génome de référence|Etape-00-Genome-de-reference]]
- Étape 1 : [[Démultiplexage (sabre)|Etape-01-Demultiplexage]]
- Étape 2 : [[Conversion en Phred+33 (seqtk)|Etape-02-Conversion-Phred33]]
- Étapes 3 et 5 : [[Contrôle de qualité (FastQC, MultiQC)|Etapes-03-05-Controle-qualite]]
- Étape 4 : [[Nettoyage des lectures (cutadapt)|Etape-04-Cutadapt]]
- Étape 6 : [[Alignement (BWA)|Etape-06-Alignement]]
- Étape 7 : [[Filtrage des alignements (samtools)|Etape-07-Filtrage-alignements]]
- Étape 8 : [[Appel des variants (bcftools)|Etape-08-Appel-variants]]
- Étape 9 : [[Filtrage du VCF (bcftools)|Etape-09-Filtrage-VCF]]
- Étape 10 : [[Annotation fonctionnelle (SnpEff)|Etape-10-Annotation-SnpEff]]
- [[Paramètres|Parametres]]
- [[Dépannage|Depannage]]

## Fonctionnement général
- **Un seul script, aucune intervention manuelle.** Les étapes s'enchaînent dans l'ordre ; chacune lit les sorties de la précédente.
- **Arrêt à la première erreur.** Le script utilise `set -euo pipefail` : si une commande échoue, il s'arrête immédiatement au lieu de continuer avec des fichiers incomplets.
- **Vérifications au démarrage.** Avant la première étape, le script vérifie que tous les outils sont disponibles et que chaque fichier brut a son fichier de barcodes.
- **Un dossier par étape.** Chaque étape écrit ses fichiers dans `results/NN_etape/` et ses journaux dans `logs/NN_etape/`. Ces deux dossiers sont vidés au début de l'étape, pour ne pas mélanger deux exécutions.
- **Aucun chemin ni nom d'échantillon codé en dur.** Les chemins sont calculés à partir de l'emplacement du script, et les noms d'échantillons sont lus dans les fichiers de barcodes.

## Organisation des fichiers
```
data/
├── raw/          fichiers FASTQ bruts (.fq, .fastq, .fq.gz, .fastq.gz)
├── barcode/      un fichier de barcodes par fichier brut, même nom avec .txt
├── refgenome/    génome de référence (.fa/.fasta/.fna) ou son index BWA
└── snpeff/       base SnpEff (téléchargée automatiquement)
results/NN_etape/ sorties de chaque étape
logs/NN_etape/    journaux de chaque étape
tools/sabre/      sabre, compilé automatiquement s'il est absent
```

## Résumé de l'exécution sur le jeu de données test
Durée : environ 6 minutes avec 4 fils d'exécution.

| Étape | Résultat |
|---|---|
| 1. Démultiplexage | 250 000 lectures, 108 328 attribuées à 48 échantillons (43 %) |
| 2. Conversion | Qualités détectées en Phred+64, converties en Phred+33 |
| 4. cutadapt | 108 289 lectures traitées, 97 201 conservées ; aucun échantillon retiré |
| 6. Alignement | 94 786 alignements sur 97 422 (97 %) |
| 7. Filtrage MAPQ | 74 860 alignements conservés |
| 8. Appel | 5 881 variants (4 819 SNP, 1 062 indels) |
| 9. Filtrage VCF | 13 SNP |
| 10. Annotation | 12 SNP annotés (impact MODIFIER), 1 sur un scaffold non annoté |
