# Étape 9 : filtrage du VCF (bcftools)

Cette étape permet de retirer du VCF brut les variants peu fiables (erreurs de séquençage ou d'alignement) et ceux qui ne sont pas informatifs.

**Outils :** bcftools view, bcftools +fill-tags, bcftools stats, MultiQC\
**Entrée :** `results/08_bcftools/variants.vcf.gz`\
**Sorties :**
- `results/09_filtre_vcf/variants_filtres.vcf.gz` et son index `.tbi`
- `results/09_filtre_vcf/multiqc_filtre_vcf.html`

**Journaux :** `logs/09_filtre_vcf/` (`resume.txt`, `filter.log`, `variants_filtres.stats`)

## Actions et seuils
Les filtres sont appliqués en trois temps.

**1. Filtres sur chaque variant**
| Critère | Paramètre | Défaut | Justification |
|---|---|---|---|
| Variant biallélique (`-m2 -M2`) | — | — | Un seul allèle alternatif : format attendu par la plupart des analyses génétiques. |
| SNP seulement (`-v snps`) | `KEEP_INDELS` | `non` pour Ion Torrent, `oui` sinon | Ion Torrent fait beaucoup d'erreurs d'insertion et de délétion dans les homopolymères ; ses indels sont surtout de faux positifs. |
| Qualité du variant | `VCF_QUAL` | `30` | Probabilité d'erreur inférieure à 1 sur 1 000. |
| Lectures portant l'allèle alternatif (`DP4[2]+DP4[3]`) | `MIN_ALT_READS` | `2` | Un allèle vu dans une seule lecture est souvent une erreur de séquençage. |

**2. Recalcul des statistiques** (`+fill-tags`) : fréquence de l'allèle mineur (`MAF`) et proportion de génotypes manquants (`F_MISSING`), calculées à partir des génotypes de tous les échantillons.

**3. Filtres sur l'ensemble des échantillons**
| Critère | Paramètre | Défaut | Justification |
|---|---|---|---|
| Génotypes manquants | `MAX_MISSING` | `0.8` | Un variant génotypé chez moins de 20 % des échantillons est peu utile. |
| Fréquence de l'allèle mineur | `MIN_MAF` | `0` (désactivé) | Retire les sites dont l'allèle mineur est trop rare. Désactivé par défaut : voir ci-dessous. |

## Journaux
`resume.txt` donne le nombre de variants avant et après filtrage, et les critères utilisés.

## Résultat sur le jeu test
5 881 variants avant filtrage, **226 SNP** après. Le rapport transitions/transversions (Ts/Tv) passe à 2,37, une valeur typique de vrais SNP chez les plantes.

La plupart des variants bruts sont retirés par le filtre de qualité : le jeu de données test contient environ 2 000 lectures par échantillon, soit en moyenne environ une lecture par locus et par échantillon. Beaucoup de variants ne sont vus que dans un seul échantillon, avec une seule lecture.

**Génotypes des 226 SNP :** 5 596 × `1/1`, 12 × `0/0`, 38 × `0/1` (0,7 % d'hétérozygotes, attendu pour le soya, une espèce autogame) et 5 202 × `./.` (manquants).

**Pourquoi le filtre MAF est désactivé.** 213 des 226 SNP sont `1/1` chez tous les échantillons génotypés : ce sont des différences fixes entre ces 48 lignées et la variété de référence (Williams 82). Leur fréquence de l'allèle mineur vaut 0. Avec `MIN_MAF=0.01`, il ne resterait que 13 SNP, les seuls polymorphes à l'intérieur de la population. Ces SNP fixes sont de vrais variants, mais ils sont inutiles pour une GWAS ou de la cartographie génétique dans cette population : utiliser `MIN_MAF=0.01` ou plus pour ces analyses.

Avec `KEEP_INDELS=oui`, on obtient aussi 21 indels.

## Avertissements et erreurs possibles
| Symptôme | Cause et solution |
|---|---|
| 0 variant après filtrage | Profondeur de séquençage insuffisante ou filtres trop stricts. Lire `resume.txt`, puis assouplir `VCF_QUAL`, `MIN_ALT_READS` ou `MAX_MISSING`. |
| Message dans `filter.log` | Ce fichier est vide quand tout se passe bien. Sinon, il contient l'erreur de bcftools (souvent une expression de filtre invalide après modification d'un paramètre). |
