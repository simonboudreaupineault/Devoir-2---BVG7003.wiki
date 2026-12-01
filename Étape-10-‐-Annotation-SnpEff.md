# Étape 10 : annotation fonctionnelle (SnpEff)

Cette étape vise à prédire l'effet de chaque variant sur les gènes : variant dans un intron, dans une région non traduite (UTR), synonyme, faux-sens, création d'un codon stop, région intergénique, etc. Chaque effet reçoit un impact : `HIGH`, `MODERATE`, `LOW` ou `MODIFIER` (hors de la séquence codante).

**Outils :** SnpEff, bcftools annotate, python3, MultiQC\
**Entrée :** `results/09_filtre_vcf/variants_filtres.vcf.gz`\
**Sorties :**
- `results/10_snpeff/variants_annotes.vcf.gz` et son index `.tbi`
- `results/10_snpeff/snpeff_resume.html` (rapport SnpEff) et `snpeff_resume.csv`
- `results/10_snpeff/multiqc_snpeff.html`
- `results/10_snpeff/chr_vers_snpeff.txt` et `chr_vers_reference.txt` (correspondance des noms de chromosomes)

**Journaux :** `logs/10_snpeff/` (`download.log`, `dump.log`, `chromosomes.log`, `rename.log`, `snpeff.log`)

## Actions
1. **Téléchargement de la base** de l'espèce (`SNPEFF_DB`, `Glycine_max` par défaut) dans `data/snpeff/`, seulement si elle est absente.
2. **Correspondance des noms de chromosomes.** Le génome de référence nomme les chromosomes `Chr01` à `Chr20`, alors que la base SnpEff les nomme `1` à `20`. Le script associe chaque séquence du génome à celle de la base qui a :
   - le même nom, ou le même nom sans le préfixe `chr` ni les zéros initiaux,
   - **et** exactement la même longueur, pour éviter d'associer deux séquences différentes.
3. **Annotation.** Les chromosomes sont renommés vers les noms de la base, SnpEff annote les variants, puis les noms d'origine sont remis. Le VCF annoté utilise donc les mêmes noms que les autres VCF du pipeline.

L'annotation est ajoutée dans le champ `INFO/ANN` du VCF, au format `allèle|effet|impact|gène|...`.

## Résultat sur le jeu test
`chromosomes.log` : 20 chromosomes associés ; les 1 170 scaffolds n'ont pas de correspondance dans la base.

12 des 13 SNP sont annotés, tous d'impact `MODIFIER` :
| Effet | Nombre |
|---|---|
| Intron | 4 |
| UTR 3' | 4 |
| En aval d'un gène | 2 |
| UTR 5' | 1 |
| Intergénique | 1 |

Le 13e SNP est sur `scaffold_633`, absent de la base SnpEff : son annotation est `ERROR_CHROMOSOME_NOT_FOUND`.

## Avertissements et erreurs possibles
| Message | Explication |
|---|---|
| `ERROR_CHROMOSOME_NOT_FOUND` dans le champ `ANN` | Le variant est sur une séquence absente de la base SnpEff (ici, un scaffold). Normal pour les scaffolds. Si tous les variants l'ont, les noms de chromosomes ne correspondent pas : lire `chromosomes.log`. |
| `WARNING : No mitochondrion chromosome found`, `START codon errors`, `STOP codon warnings` (rapport SnpEff) | Vérifications internes de la base SnpEff. Elles concernent quelques transcrits de la base et ne sont pas des erreurs du pipeline. |
| Échec du téléchargement (`download.log`) | Pas d'accès à Internet, ou nom de base invalide. La liste des bases s'obtient avec `snpEff databases`. |
| `java.lang.OutOfMemoryError` dans `snpeff.log` | Mémoire insuffisante pour SnpEff. Augmenter `SNPEFF_MEM` (ex. `SNPEFF_MEM=8g`). |
| `Unable to locate a Java Runtime` | Environnement conda non activé. |
