# Étape 0 : préparation du génome de référence
- **Outils :** python3 (numpy), samtools, bwa
- **Entrée :** `data/refgenome/` (le génome FASTA, ou seulement son index BWA)
- **Sorties :** dans `data/refgenome/`, le FASTA, son index `.fai` et l'index BWA (`.amb`, `.ann`, `.bwt`, `.pac`, `.sa`)
- **Journaux :** `logs/00_refgenome/`

## Rôle
Le génome de référence est nécessaire à l'alignement (étape 6), à l'appel de variants (étape 8) et à l'annotation (étape 10). Cette étape s'assure que tous les fichiers dont ces étapes ont besoin existent.

## Actions
1. **Recherche du génome.** Le script cherche un seul fichier `.fa`, `.fasta` ou `.fna` dans `data/refgenome/`. S'il n'y en a pas, il cherche un index BWA (`.pac`).
2. **Reconstruction du FASTA si nécessaire.** Si l'index BWA est présent, mais pas le FASTA. Le FASTA est alors reconstruit à partir de l'index.
3. **Index `.fai`** (`samtools faidx`) : requis par bcftools pour accéder rapidement à une région du génome.
4. **Index BWA** (`bwa index`) : requis par l'alignement.

## Erreurs possibles
| Message | Cause et solution |
|---|---|
| `Aucun génome de référence (.fa, .fasta, .fna) ni index BWA (.pac) dans ...` | Le dossier `data/refgenome/` est vide ou mal nommé. Y copier le contenu du dossier `refgenome` du cours. |
| `Plusieurs génomes de référence trouvés dans ...` | Le dossier contient plusieurs génomes. N'en garder qu'un. |
| `Erreur : la longueur totale ne correspond pas au .pac` (dans `pac2fasta.log`) | Les fichiers `.pac`, `.ann` et `.amb` ne proviennent pas du même index, ou l'un d'eux est corrompu. Les recopier. |
| `bwa index` interrompu | Manque de mémoire ou d'espace disque. Supprimer les fichiers d'index partiels (`.bwt`, `.sa`) et relancer. |
