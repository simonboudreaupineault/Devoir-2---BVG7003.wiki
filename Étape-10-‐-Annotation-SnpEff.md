# Étape 10 : annotation fonctionnelle (SnpEff)

Cette étape prédit l'effet de chaque variant sur les gènes. Chaque effet reçoit un impact : `HIGH`, `MODERATE`, `LOW` ou `MODIFIER`.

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
2. **Correspondance des noms de chromosomes.** Le génome de référence et la base SnpEff ne nomment pas toujours les séquences de la même façon. Par exemple, le génome utilise `Chr01` à `Chr20`, alors que la base utilise `1` à `20`. Le script associe chaque séquence du génome à celle de la base qui a :
   - le même nom, ou le même nom sans le préfixe `chr` ni les zéros initiaux ;
   - **et** exactement la même longueur, pour éviter d'associer deux séquences différentes.
3. **Annotation.** Les chromosomes sont renommés vers les noms de la base, SnpEff annote les variants, puis les noms d'origine sont remis. Le VCF annoté utilise donc les mêmes noms que les autres VCF du pipeline.

L'annotation est ajoutée dans le champ `INFO/ANN` du VCF, au format `allèle|effet|impact|gène|...|changement nucléotidique|changement protéique`.

## Résultat sur le jeu test
Les 1 190 séquences du génome ont une correspondance dans la base SnpEff :
- 20 chromosomes renommés (`Chr01` → `1`, …) ; `chromosomes.log` indique `Séquences renommées pour SnpEff : 20` ;
- 1 170 scaffolds (`KZ...`) qui portent déjà le même nom dans la base.

Les 226 SNP filtrés sont tous annotés (effet principal de chaque variant) :
| Effet | Impact | Nombre |
|---|---|---|
| En amont d'un gène | MODIFIER | 77 |
| Intergénique | MODIFIER | 51 |
| Intron | MODIFIER | 36 |
| Faux-sens | MODERATE | 24 |
| En aval d'un gène | MODIFIER | 23 |
| UTR 5' | MODIFIER | 5 |
| Synonyme | LOW | 5 |
| UTR 3' | MODIFIER | 4 |
| Site accepteur d'épissage | HIGH | 1 |

Le seul variant d'impact `HIGH` est sur `Chr01` (position 44 609 161), dans un site d'épissage du gène `GLYMA_01G130600`. Ce même gène porte aussi 5 des 24 variants faux-sens. Les détails sont dans `results/10_snpeff/snpeff_resume.html`.

## Avertissements et erreurs possibles
| Message | Explication |
|---|---|
| `ERROR_CHROMOSOME_NOT_FOUND` dans le champ `ANN` | Le variant est sur une séquence absente de la base SnpEff, ou dont le nom ne correspond pas. Si tous les variants l'ont, le génome et la base ne correspondent pas (mauvaise version du génome ou mauvaise base) : lire `chromosomes.log`. |
| `WARNING : No mitochondrion chromosome found`, `START codon errors`, `STOP codon warnings` (dans `dump.log`) | Vérifications internes de la base SnpEff. Elles concernent quelques transcrits de la base et ne sont pas des erreurs du pipeline. |
| Échec du téléchargement (`download.log`) | Pas d'accès à Internet, ou nom de base invalide. La liste des bases s'obtient avec `snpEff databases`. |
| `java.lang.OutOfMemoryError` dans `snpeff.log` | Mémoire insuffisante pour SnpEff. Augmenter `SNPEFF_MEM` (ex. `SNPEFF_MEM=8g`). |
| `Unable to locate a Java Runtime` | Environnement conda non activé. |