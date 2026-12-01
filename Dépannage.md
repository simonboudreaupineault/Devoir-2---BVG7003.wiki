# Dépannage

En cas d'arrêt du pipeline, le message d'erreur en cause est affiché dans le journal global : `logs/pipeline.log`. Un exemple d'un journal complet de l'exécution sur le jeu de données test se trouve dans `exemples/pipeline.log`.

## Trouver l'étape qui a échoué
Le script s'arrête à la première erreur. Pour savoir où et pourquoi :
1. **Lire la fin de `logs/pipeline.log`.** La dernière ligne `Étape N` indique l'étape en cours au moment de l'arrêt, et la ligne `ERREUR` qui suit donne le message.
2. **Lire les journaux détaillés de cette étape** dans `logs/NN_etape/`. Chaque outil y écrit ses messages, échantillon par échantillon pour la plupart des étapes.
3. **Consulter la page de l'étape** dans ce wiki, section « Erreurs possibles ».

Quand un outil échoue en cours d'étape, le message est :
```
ERREUR : arrêt du pipeline (ligne N), voir les journaux de la dernière étape dans logs/
```
`N` est la ligne du script où la commande a échoué. Elle permet de savoir quel outil est en cause.

| Étape | Journaux détaillés |
|---|---|
| sabre (installation) | `logs/00_sabre/` (`clone.log`, `make.log`) |
| 0 | `logs/00_refgenome/` |
| 1 | `logs/01_sabre/` |
| 2 | `logs/02_phred33/` |
| 3 | `logs/03_preqc/` |
| 4 | `logs/04_cutadapt/` |
| 5 | `logs/05_postqc/` |
| 6 | `logs/06_bwa/` |
| 7 | `logs/07_filtre/` |
| 8 | `logs/08_bcftools/` |
| 9 | `logs/09_filtre_vcf/` |
| 10 | `logs/10_snpeff/` |

## Erreurs détectées au démarrage
Ces vérifications ont lieu avant la première étape. Le script s'arrête avec un message clair, dans le terminal et dans `logs/pipeline.log`.

| Message | Cause et solution |
|---|---|
| `ERREUR : outil introuvable : ...` | L'environnement conda n'est pas activé : `conda activate devoir2`. |
| `ERREUR : aucun fichier fastq brut dans ...` | Aucun fichier `.fq`, `.fastq`, `.fq.gz` ou `.fastq.gz` dans `data/raw/`. |
| `ERREUR : fichier de barcodes introuvable : ...` | Chaque fichier brut doit avoir un fichier de barcodes du même nom dans `data/barcode/` (ex. `run1.fq.gz` → `run1.txt`). |
| `ERREUR : aucun génome de référence (.fa, .fasta, .fna) dans ...` | `data/refgenome/` ne contient pas de génome FASTA. |
| `ERREUR : plusieurs génomes de référence dans ..., un seul est attendu` | `data/refgenome/` doit contenir un seul fichier FASTA. |

## Relancer le pipeline
Le pipeline peut être relancé autant de fois que nécessaire : chaque étape vide ses dossiers avant de commencer, et `logs/pipeline.log` est réécrit à chaque exécution. Le génome indexé, sabre et la base SnpEff sont conservés, donc les exécutions suivantes sont plus rapides.
