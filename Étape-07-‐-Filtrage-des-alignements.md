# Étape 7 : filtrage des alignements (samtools)

Filtrer les alignements peu fiables, pour que l'appel de variants ne soit pas faussé par des lectures mal placées.

**Outils :** samtools view, samtools index, samtools flagstat, MultiQC\
**Entrée :** `results/06_bwa/<ECHANTILLON>.bam`\
**Sorties :**
- `results/07_filtre/<ECHANTILLON>.bam` et son index `.bam.bai`
- `results/07_filtre/multiqc_filtre.html`

**Journaux :** `logs/07_filtre/` (`<ECHANTILLON>.log`, `<ECHANTILLON>.flagstat`)

## Actions et seuils
Commande : `samtools view -b -q MAPQ -F 2308`

| Option | Effet | Justification |
|---|---|---|
| `-q MAPQ` | Garde les alignements de qualité de cartographie (MAPQ) supérieure ou égale au seuil | Une lecture de MAPQ faible peut aussi bien venir d'un autre endroit du génome, par exemple une région répétée ou un gène dupliqué (fréquent chez le soya, génome paléopolyploïde). |
| `-F 2308` | Retire les lectures non alignées (4), les alignements secondaires (256) et supplémentaires (2048) | Chaque lecture ne doit compter qu'une fois, à sa meilleure position. |

Le seuil de MAPQ dépend de la technologie (`PLATFORM`) :
- **Ion Torrent** (défaut) : `MAPQ=10`. Les erreurs d'insertion et de délétion propres à Ion Torrent font baisser la qualité de cartographie de lectures pourtant bien placées.
- **Autres technologies** (ex. Illumina) : `MAPQ=20`.

## Résultat sur le jeu test
74 860 alignements conservés sur 94 786 alignés (79 %).

## Erreurs possibles
| Symptôme | Cause et solution |
|---|---|
| BAM filtrés presque vides | Seuil `MAPQ` trop élevé pour les données. Comparer `multiqc_bwa.html` et `multiqc_filtre.html`, et baisser `MAPQ` si nécessaire. |
| `[main_samview] fail to read the header` dans `<ECHANTILLON>.log` | BAM de l'étape 6 incomplet. Vérifier les journaux de l'étape 6. |
