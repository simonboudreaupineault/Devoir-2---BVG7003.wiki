# Étape 1 : démultiplexage (sabre)

Les lectures de tous les échantillons sont séquencées ensemble. L'outil sabre lit le barcode associé à chaque lecture de séquençage et regroupe les lectures ayant le même barcode dans un même fichier, c'est le démultiplexage.

- **Outil :** sabre (mode `se`, lectures *single-end*)
- **Entrées :** `data/raw/<RUN>.fq.gz` et `data/barcode/<RUN>.txt`
- **Sorties :** `results/01_demultiplex/` (un FASTQ par échantillon, plus `unknown_<RUN>.fastq`)
- **Journaux :** `logs/01_sabre/<RUN>.log`

## Actions
- Pour chaque fichier brut, sabre utilise le fichier de barcodes du même nom (`FC20150701_1.fq.gz` → `FC20150701_1.txt`).
- Le fichier de barcodes contient une ligne par échantillon : `BARCODE NOM_DU_FICHIER.fq`. Le nom de l'échantillon est tiré de ce nom de fichier.
- Aucune différence n'est tolérée dans le barcode (comportement par défaut de sabre).
- Les lectures sans barcode reconnu vont dans `unknown_<RUN>.fastq`.

## Installation de sabre
sabre n'est pas disponible sur conda. S'il n'est pas dans le `PATH`, le script le télécharge depuis GitHub (version `039a55e`) dans `tools/sabre/` et le compile avec le compilateur et la zlib de l'environnement conda. Les journaux de cette opération sont dans `logs/00_sabre/`.

## Erreurs et avertissements possibles
| Symptôme | Cause et solution |
|---|---|
| `ERREUR : fichier de barcodes introuvable : ...` | Le fichier de barcodes doit porter le même nom que le fichier brut, avec l'extension `.txt`. |
| Échec de compilation (voir `logs/00_sabre/make.log`) | Environnement conda non activé (compilateur ou zlib manquant). Activer `devoir2` et relancer. |
| Échec du téléchargement (voir `logs/00_sabre/clone.log`) | Pas d'accès à Internet ou `git` absent. |
| Presque toutes les lectures dans `unknown_*.fastq` | Mauvais fichier de barcodes, ou barcodes qui ne sont pas au début des lectures. |
| Un échantillon a très peu de lectures | Barcode erroné dans le fichier, ou échantillon peu séquencé. Ses génotypes seront surtout manquants dans le VCF. |
