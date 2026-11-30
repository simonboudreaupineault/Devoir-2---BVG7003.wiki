# Étape 2 : conversion des qualités en Phred+33
Dans un FASTQ, la qualité de chaque base est écrite sous forme d'un caractère. Deux encodages existent :
- **Phred+33** : l'encodage actuel, attendu par cutadapt, FastQC et BWA ;
- **Phred+64** : l'ancien standard, utilisé par le jeu de données test.

Pour être en mesure de bien filtrer les lectures de séquençage, il faut convertir les données en encodage Phred+33.

- **Outils :** python3 (détection), seqtk
- **Entrée :** FASTQ démultiplexés (`results/01_demultiplex/`)
- **Sortie :** `results/02_phred33/<ECHANTILLON>.fq`
- **Journaux :** `logs/02_phred33/encodage.log` et `logs/02_phred33/<ECHANTILLON>.log`

## Actions
1. **Détection de l'encodage** pour chaque fichier brut, sur ses 100 000 premières lectures. Si un caractère de qualité est inférieur à `@` (code 64), l'encodage est Phred+33 ; sinon, il est Phred+64.
2. **Conversion** avec `seqtk seq -Q64 -V`, seulement pour les fichiers en Phred+64. Les fichiers déjà en Phred+33 sont recopiés tels quels.
3. **Retrait des lectures vides** (`-L 1`). Après retrait du barcode, certaines lectures n'ont plus aucune base ; seqtk les écrirait au format FASTA, ce qui ferait planter FastQC.

## Résultat sur le jeu test
`encodage.log` : `FC20150701_1 : qualités en Phred+64`. 39 lectures vides ont été retirées.

## Erreurs possibles
| Symptôme | Cause et solution |
|---|---|
| `Le module Python numpy est introuvable` | Environnement conda non activé. |
| Encodage détecté incorrect | Un fichier Phred+33 dont toutes les bases ont une qualité de 31 ou plus serait pris pour du Phred+64. C'est très rare sur 100 000 lectures. Vérifier `encodage.log` et les graphiques de qualité de l'étape 3. |
| Fichier d'échantillon vide | Aucune lecture attribuée par sabre à cet échantillon ; voir l'étape 1. |
