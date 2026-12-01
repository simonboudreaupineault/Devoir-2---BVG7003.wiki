# Pipeline d'appel de variants (BVG-7003)

Ce wiki décrit, étape par étape, le fonctionnement du script `scripts/variant_calling.sh` : ce que fait chaque étape, les seuils utilisés et leur justification, les fichiers produits, les journaux à consulter et les erreurs ou avertissements possibles.

Pour l'installation et le lancement, voir le [README](https://github.com/simonboudreaupineault/Devoir-2---BVG7003#readme).

**Étapes**
- [[0. Génome de référence|Étape 00 ‐ Génome de référence]]
- [[1. Démultiplexage|Étape 01 ‐ Démultiplexage]]
- [[2. Phred+33|Étape 02 ‐ Conversion Phred33]]
- [[3 et 5. Contrôle de qualité|Étapes 03 et 05 ‐ Contrôle qualité]]
- [[4. cutadapt|Étape 04 ‐ Cutadapt]]
- [[6. Alignement|Étape 06 ‐ Alignement]]
- [[7. Filtrage des alignements|Étape 07 ‐ Filtrage des alignements]]
- [[8. Appel des variants|Étape 08 ‐ Appel des variants]]
- [[9. Filtrage du VCF|Étape 09 ‐ Filtrage du VCF]]
- [[10. Annotation SnpEff|Étape 10 ‐ Annotation SnpEff]]

**Référence**
- [[Paramètres|Paramètres]]
- [[Dépannage|Dépannage]]

