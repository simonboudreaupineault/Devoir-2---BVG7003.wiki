# Étape 8 : appel des SNP et des indels (bcftools)

Cette étape permet de comparer, position par position, les lectures alignées au génome de référence pour trouver les sites où au moins un échantillon diffère (SNP et indels), et attribuer un génotype à chaque échantillon.

**Outils :** bcftools mpileup, bcftools call, bcftools stats, MultiQC\
**Entrées :** BAM filtrés (`results/07_filtre/`) et génome de référence\
**Sorties :**\
- `results/08_bcftools/variants.vcf.gz` et son index `.tbi`
- `results/08_bcftools/bam_list.txt` (liste des BAM analysés)
- `results/08_bcftools/multiqc_bcftools.html`

**Journaux :** `logs/08_bcftools/` (`mpileup.log`, `call.log`, `variants.stats`)

## Rôle
Comparer, position par position, les lectures alignées au génome de référence pour trouver les sites où au moins un échantillon diffère (SNP et indels), et attribuer un génotype à chaque échantillon.

## Actions
1. **`bcftools mpileup`** examine toutes les positions couvertes par les lectures et calcule, pour chaque échantillon, la vraisemblance de chaque génotype possible.
   - Tous les échantillons sont analysés **ensemble** : un variant vu chez plusieurs échantillons est appelé avec plus de confiance, et chaque échantillon reçoit un génotype à ce site.
   - `-a FORMAT/AD,FORMAT/DP` ajoute pour chaque échantillon la profondeur par allèle (AD) et la profondeur totale (DP).
2. **`bcftools call -m -v`** choisit le génotype le plus probable (`-m` : modèle multiallélique, le modèle recommandé) et ne garde que les sites variables (`-v`).
3. **`bcftools index`** indexe le VCF et **`bcftools stats`** compte les variants par type et par échantillon.

## Format du VCF
Chaque ligne est un variant : chromosome, position, allèle de référence (REF), allèle alternatif (ALT), qualité (QUAL), informations sur le site (INFO, dont DP4 : nombre de lectures de référence et alternatives sur chaque brin), puis une colonne par échantillon avec son génotype (GT : `0/0` référence, `0/1` hétérozygote, `1/1` alternatif, `./.` manquant).

## Résultat sur le jeu test
5 881 variants : 4 819 SNP et 1 062 indels. Ce VCF n'est pas filtré : il contient beaucoup de faux positifs, retirés à l'étape 9.

## Avertissements et erreurs possibles
| Message | Explication |
|---|---|
| `[mpileup] maximum number of reads per input file set to -d 250` | Information normale : au plus 250 lectures par échantillon sont lues à chaque position. Sans effet sur des données GBS peu profondes. |
| `[mpileup] 48 samples in 48 input files` | Information normale : nombre d'échantillons analysés. À vérifier par rapport au nombre attendu. |
| `bam_list.txt` vide et arrêt de `mpileup` | Aucun BAM à analyser : l'alignement a échoué. Voir l'étape 6. |
| Erreur de `mpileup` sur une séquence introuvable | Le génome de référence ne correspond pas à celui utilisé pour l'alignement. Lire `mpileup.log`. |
| VCF vide | Aucune lecture alignée après filtrage. Voir `multiqc_filtre.html` (étape 7). |
