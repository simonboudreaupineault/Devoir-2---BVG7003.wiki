# Étape 6 : alignement sur le génome de référence (BWA)

Trouver, pour chaque lecture, sa position d'origine sur le génome de référence. C'est en comparant les lectures alignées au même endroit qu'on peut repérer les variants.

**Outils :** bwa mem, samtools sort, samtools index, samtools flagstat, MultiQC
**Entrées :** `results/04_cutadapt/<ECHANTILLON>.fq` et le génome indexé (étape 0)
**Sorties :**
- `results/06_bwa/<ECHANTILLON>.bam` et son index `.bam.bai`
- `results/06_bwa/multiqc_bwa.html`

**Journaux :** `logs/06_bwa/` (`<ECHANTILLON>.bwa.log`, `<ECHANTILLON>.sort.log`, `<ECHANTILLON>.flagstat`)

## Actions
1. Le script vérifie que l'index BWA est complet (`.amb`, `.ann`, `.bwt`, `.pac`, `.sa`).
2. **`bwa mem`** aligne les lectures. L'algorithme `mem` convient aux lectures de 70 pb et plus, comme celles d'Ion Torrent.
3. Un **read group** (`@RG`) est ajouté à chaque BAM : `ID` et `SM` (nom de l'échantillon) et `PL` (technologie, `PLATFORM`). bcftools s'en sert à l'étape 8 pour savoir à quel échantillon appartient chaque lecture.
4. **`samtools sort`** trie les alignements par position sur le génome et écrit un BAM (format SAM compressé). Le tri est nécessaire pour l'indexation.
5. **`samtools index`** crée l'index `.bai`, qui permet d'accéder rapidement à une région.
6. **`samtools flagstat`** compte les lectures alignées ; MultiQC regroupe ces statistiques.

## Résultat sur le jeu test
94 786 alignements sur 97 422 (97 %). Un taux d'alignement aussi élevé indique que le génome de référence correspond bien à l'espèce séquencée.

## Erreurs possibles
| Symptôme | Cause et solution |
|---|---|
| `Index BWA incomplet : ... introuvable` | Un fichier de l'index manque. Supprimer les fichiers d'index de `data/refgenome/` (en gardant le FASTA) et relancer : l'étape 0 les recrée. |
| Taux d'alignement faible dans `multiqc_bwa.html` | Mauvais génome de référence, contamination, ou adaptateur mal retiré (voir l'étape 5). |
| `[E::bwa_idx_load_from_disk]` dans `<ECHANTILLON>.bwa.log` | Index corrompu ou incompatible. Le recréer comme ci-dessus. |
| Manque de mémoire pendant `samtools sort` | Réduire `THREADS`. |
