# Pipeline d'appel de variants (BVG-7003)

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

## Organisation des fichiers
```
data/
├── raw/          fichiers FASTQ bruts
├── barcode/      un fichier de barcodes par fichier brut, même nom avec .txt
├── refgenome/    génome de référence (.fa/.fasta/.fna) ou son index BWA
└── snpeff/       base SnpEff (téléchargée automatiquement)

results/NN_etape/ résultats de chaque étape
logs/NN_etape/    journaux de chaque étape
tools/sabre/      sabre, compilé automatiquement s'il est absent
```
