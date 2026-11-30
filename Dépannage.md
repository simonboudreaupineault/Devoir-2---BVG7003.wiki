# Dépannage

## Trouver l'étape qui a échoué
Le script s'arrête à la première erreur et affiche un message dans le terminal. Pour savoir où il s'est arrêté :
1. Repérer le dernier dossier créé dans `logs/` : c'est l'étape en cours au moment de l'arrêt.
2. Lire les journaux de ce dossier. Chaque outil y écrit ses messages, échantillon par échantillon.
3. Consulter la page de l'étape dans ce wiki, section « Erreurs possibles ».

```bash
ls -t logs/ | head -1          # dernière étape lancée
ls -t logs/<etape>/ | head -3  # journaux les plus récents de cette étape
```

## Erreurs détectées au démarrage
Ces vérifications ont lieu avant la première étape. Le script s'arrête avec un message clair.

| Message | Cause et solution |
|---|---|
| `Outil introuvable : ...` | L'environnement conda n'est pas activé : `conda activate devoir2`. |
| `Le module Python numpy est introuvable` | Même cause. |
| `KEEP_INDELS doit valoir oui ou non` | Valeur invalide pour `KEEP_INDELS`. |
| `Aucun fichier fastq brut trouvé dans ...` | Aucun fichier `.fq`, `.fastq`, `.fq.gz` ou `.fastq.gz` dans `data/raw/`. |
| `Fichier de barcodes introuvable pour ...` | Chaque fichier brut doit avoir un fichier de barcodes du même nom dans `data/barcode/` (ex. `run1.fq.gz` → `run1.txt`). |
| `Aucun génome de référence ...` | `data/refgenome/` ne contient ni FASTA ni index BWA. |
| `Plusieurs génomes de référence trouvés ...` | `data/refgenome/` doit contenir un seul génome. |

## Erreurs pendant l'exécution
| Étape | Symptôme | Page |
|---|---|---|
| 0 | `Erreur : la longueur totale ne correspond pas au .pac` | [Étape 0](Etape-00-Genome-de-reference) |
| 1 | Échec de compilation de sabre, presque toutes les lectures non attribuées | [Étape 1](Etape-01-Demultiplexage) |
| 3, 5 | `Unable to locate a Java Runtime` | [Étapes 3 et 5](Etapes-03-05-Controle-qualite) |
| 4 | Avertissement de cutadapt sur l'adaptateur, échantillons retirés | [Étape 4](Etape-04-Cutadapt) |
| 6 | `Index BWA incomplet`, faible taux d'alignement | [Étape 6](Etape-06-Alignement) |
| 7 | BAM filtrés presque vides | [Étape 7](Etape-07-Filtrage-alignements) |
| 8 | Aucun BAM à analyser | [Étape 8](Etape-08-Appel-variants) |
| 9 | 0 variant après filtrage | [Étape 9](Etape-09-Filtrage-VCF) |
| 10 | `ERROR_CHROMOSOME_NOT_FOUND`, manque de mémoire | [Étape 10](Etape-10-Annotation-SnpEff) |

## Relancer le pipeline
Le pipeline peut être relancé autant de fois que nécessaire : chaque étape vide ses dossiers avant de commencer. Le génome indexé, sabre et la base SnpEff sont conservés, donc les exécutions suivantes sont plus rapides.
