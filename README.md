# RNA-seq Differential Expression Analysis Pipeline

Pipeline complet d'analyse RNA-seq avec QC, trimming, alignement, quantification, analyse différentielle et enrichissement fonctionnel.

## Structure du Projet
```
rna-seq-project/
├── data/
│   ├── arabidopsis/          # Données Arabidopsis
│   └── spinach/              # Données Spinach
├── results/
│   ├── arabidopsis/          # Résultats Arabidopsis
│   └── spinach/              # Résultats Spinach
├── scripts/
│   ├── 01_qc.py              # Quality Control
│   ├── 02_trim.py            # Trimming
│   ├── 03_align.py           # Alignement
│   ├── 04_quantify.py        # Quantification
│   ├── 05_deseq2.py          # Analyse différentielle
│   ├── 06_visualize.py       # Visualisations
│   ├── 07_enrichment.py      # Enrichissement fonctionnel
│   ├── fix_data.py           # Correction des données
│   └── run_pipeline.py       # Pipeline complet
├── config.yaml               # Configuration
└── requirements.txt          # Dépendances Python
```

## Installation
```bash
conda create -n rnaseq python=3.10
conda activate rnaseq
pip install -r requirements.txt
```

## Utilisation

### 1. Préparer les données
```bash
python scripts/fix_data.py
```

### 2. Exécuter le pipeline complet
```bash
python scripts/run_pipeline.py arabidopsis
python scripts/run_pipeline.py spinach
```

Ou pour les deux datasets:
```bash
python scripts/run_pipeline.py
```

### 3. Exécuter des étapes individuelles
```bash
python scripts/01_qc.py arabidopsis
python scripts/02_trim.py arabidopsis
python scripts/03_align.py arabidopsis
python scripts/04_quantify.py arabidopsis
python scripts/05_deseq2.py arabidopsis
python scripts/06_visualize.py arabidopsis
python scripts/07_enrichment.py arabidopsis
```

## Résultats

### Arabidopsis
- **QC Reports**: `results/arabidopsis/qc/`
- **Trimmed reads**: `results/arabidopsis/trimmed/`
- **Alignement**: `results/arabidopsis/aligned/`
- **Counts normalisés**: `results/arabidopsis/counts/`
- **Analyse DE**: `results/arabidopsis/de_analysis/de_results.csv`
- **Figures**: `results/arabidopsis/figures/`
  - PCA plot
  - Heatmap des top gènes
  - Volcano plot
- **Enrichissement**: `results/arabidopsis/de_analysis/enrichment_results.csv`

### Spinach
- Structure identique à Arabidopsis

## Workflow

1. **QC**: Analyse de qualité des reads FASTQ
2. **Trimming**: Filtrage par qualité (Q≥20, longueur≥50bp)
3. **Alignement**: Pseudo-alignement des reads
4. **Quantification**: Normalisation des counts
5. **Analyse différentielle**: DESeq2-like (test t, correction FDR)
6. **Visualisation**: PCA, heatmap, volcano plot
7. **Enrichissement**: Analyse GO/KEGG

## Configuration

Modifier `config.yaml` pour ajuster:
- Chemins des fichiers
- Paramètres de qualité
- Seuils statistiques (FDR, log2FC)

## Notes

- Les scripts utilisent des implémentations simplifiées pour la portabilité
- Pour une analyse production, utiliser STAR/Salmon + DESeq2/edgeR
- Le pipeline gère automatiquement les formats CSV et TSV