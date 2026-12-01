# Paramètres

Tous les paramètres ont une valeur par défaut adaptée au jeu de données test. Pour en changer un, il suffit de le donner avant la commande, sans modifier le script. Par exemple :
```bash
PLATFORM=ILLUMINA THREADS=8 VCF_QUAL=20 bash scripts/variant_calling.sh
```

## Données d'entrée
| Paramètre | Défaut | Description |
|---|---|---|
| `RAW_DIR` | `data/raw` | Dossier des FASTQ bruts |
| `BARCODE_DIR` | `data/barcode` | Dossier des fichiers de barcodes |
| `REF_DIR` | `data/refgenome` | Dossier du génome de référence |

## Exécution
| Paramètre | Défaut | Description |
|---|---|---|
| `THREADS` | `4` | Nombre de fils d'exécution (bwa, samtools) |
| `PLATFORM` | `IONTORRENT` | Technologie de séquençage, en majuscules (`IONTORRENT`, `ILLUMINA`, ...) ; change les valeurs par défaut de `MAPQ` et `KEEP_INDELS` |

## Nettoyage des lectures (étape 4)
| Paramètre | Défaut | Description |
|---|---|---|
| `ADAP` | `AGATCGGAA` | Adaptateur 3' à retirer |
| `QUAL` | `20` | Qualité minimale des bases en 3' |
| `MINLEN` | `50` | Longueur minimale des lectures (pb) |

## Alignement (étape 7)
| Paramètre | Défaut | Description |
|---|---|---|
| `MAPQ` | `10` (Ion Torrent), `20` (autres) | Qualité de cartographie minimale |

## Filtrage du VCF (étape 9)
| Paramètre | Défaut | Description |
|---|---|---|
| `KEEP_INDELS` | `non` (Ion Torrent), `oui` (autres) | Garder les indels : `oui` ; toute autre valeur garde seulement les SNP |
| `VCF_QUAL` | `30` | Qualité minimale d'un variant |
| `MIN_ALT_READS` | `2` | Nombre minimal de lectures portant l'allèle alternatif |
| `MAX_MISSING` | `0.8` | Proportion maximale de génotypes manquants |
| `MIN_MAF` | `0` (désactivé) | Fréquence minimale de l'allèle mineur |

## Annotation (étape 10)
| Paramètre | Défaut | Description |
|---|---|---|
| `SNPEFF_DB` | `Glycine_max` | Base SnpEff de l'espèce |
| `SNPEFF_DATA` | `data/snpeff` | Dossier où la base est téléchargée |
| `SNPEFF_MEM` | `4g` | Mémoire allouée à SnpEff |
