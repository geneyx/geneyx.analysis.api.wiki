# Variant Data Model

This document defines the fields available for **SNV/INDEL** and **Structural Variant (SV)** records, including data types, brief descriptions, and supported query syntax.

> Notes:
> - Types with `?` indicate nullable values.
> - Field naming suggests multiple annotation sources (e.g., gnomAD exomes/genomes, ClinVar, HGMD, AlphaMissense, etc.).

---

## SNV / INDEL Fields

| Field | Type | Notes | Description |
|------|------|------|-------------|
| Chromosome | string |  | Chromosome identifier (e.g., `1`, `X`, `MT`). |
| PositionStart | int |  | 1-based genomic start position of the variant. |
| GT | string | HOM, HET, HEM | Genotype call for the sample. |
| Allele | byte? | 0,1 | Alternate allele index (typically `0` = reference, `1` = first ALT). |
| PhaseBlock | int? |  | Phasing block identifier for phased variants. |
| REF | string |  | Reference allele sequence. |
| ALT | string |  | Alternate allele sequence. |
| Depth | int? |  | Total read depth at the locus. |
| FILTER | string | PASS | Variant-level filter status. |
| PHENO| string |  | Phenotype value score |
| DP4_REF_P | int? |  | Ref-supporting reads on forward strand. |
| DP4_REF_M | int? |  | Ref-supporting reads on reverse strand. |
| DP4_ALT_P | int? |  | Alt-supporting reads on forward strand. |
| DP4_ALT_M | int? |  | Alt-supporting reads on reverse strand. |
| PL_HOM_REF | int? |  | Phred-scaled likelihood for homozygous reference. |
| PL_HET | int? |  | Phred-scaled likelihood for heterozygous. |
| PL_HOM_ALT | int? |  | Phred-scaled likelihood for homozygous alternate. |
| GQ | int? |  | Genotype quality score. |
| AltPercent | double? |  | Fraction/percent of reads supporting ALT (VAF). |
| RelScore | int? |  | Relative score/rank from the caller/pipeline. |
| C1000GP1_AF | string |  | 1000 Genomes Phase 1 allele frequency. |
| ESP6500_AA_AF | string |  | ESP6500 African American allele frequency. |
| ESP6500_EA_AF | string |  | ESP6500 European American allele frequency. |
| GERP_NR | string |  | GERP neutral rate metric. |
| GERP_RS | string |  | GERP rejected substitutions score (conservation). |
| PHYLOP | string |  | PhyloP conservation score. |
| LRT_PRED | string |  | LRT functional prediction label. |
| LRT_SCORE | float? |  | LRT score value. |
| MUTATIONTASTER_PRED | string |  | MutationTaster prediction label. |
| MUTATIONTASTER_SCORE | double? |  | MutationTaster score value. |
| SIFT_SCORE | string |  | SIFT score (deleteriousness). |
| UNIPROT_ACC | string |  | UniProt protein accession. |
| RsNumber | string |  | dbSNP rsID. |
| DBVER | string |  | Database/version string used in annotation. |
| DBGMAF | string |  | dbSNP global minor allele frequency. |
| AN_Adj | int? |  | Adjusted allele number in dataset/source. |
| AC_Het | int? |  | Heterozygous allele count. |
| AC_Hom | int? |  | Homozygous allele count. |
| AC_AF | double? |  | Overall allele frequency. |
| Hemi | int? |  | Hemizygous count (typically sex chromosomes). |

### gnomAD Exomes (GNE\_*)

| Field | Type | Notes | Description |
|------|------|------|-------------|
| GNE_AN_AMR | int? |  | gnomAD exomes allele number (AMR). |
| GNE_HET_AMR | int? |  | gnomAD exomes heterozygous count (AMR). |
| GNE_HOM_AMR | int? |  | gnomAD exomes homozygous count (AMR). |
| GNE_AF_AMR | double? |  | gnomAD exomes allele frequency (AMR). |
| GNE_HEMI_AMR | int? |  | gnomAD exomes hemizygous count (AMR). |
| GNE_AN_AFR | int? |  | Allele number (AFR). |
| GNE_HET_AFR | int? |  | Heterozygous count (AFR). |
| GNE_HOM_AFR | int? |  | Homozygous count (AFR). |
| GNE_AF_AFR | double? |  | Allele frequency (AFR). |
| GNE_HEMI_AFR | int? |  | Hemizygous count (AFR). |
| GNE_AN_ASJ | int? |  | Allele number (ASJ). |
| GNE_HET_ASJ | int? |  | Heterozygous count (ASJ). |
| GNE_HOM_ASJ | int? |  | Homozygous count (ASJ). |
| GNE_AF_ASJ | double? |  | Allele frequency (ASJ). |
| GNE_HEMI_ASJ | int? |  | Hemizygous count (ASJ). |
| AN_EAS | int? |  | Allele number (EAS) (legacy/alt field naming). |
| Het_EAS | int? |  | Heterozygous count (EAS) (legacy/alt field naming). |
| Hom_EAS | int? |  | Homozygous count (EAS) (legacy/alt field naming). |
| EAS_AF | double? |  | Allele frequency (EAS) (legacy/alt field naming). |
| GNE_HEMI_EAS | int? |  | Hemizygous count (EAS). |
| GNE_AN_FIN | int? |  | Allele number (FIN). |
| GNE_HET_FIN | int? |  | Heterozygous count (FIN). |
| GNE_HOM_FIN | int? |  | Homozygous count (FIN). |
| GNE_AF_FIN | double? |  | Allele frequency (FIN). |
| GNE_HEMI_FIN | int? |  | Hemizygous count (FIN). |
| GNE_AN_NFE | int? |  | Allele number (NFE). |
| GNE_HET_NFE | int? |  | Heterozygous count (NFE). |
| GNE_HOM_NFE | int? |  | Homozygous count (NFE). |
| GNE_AF_NFE | double? |  | Allele frequency (NFE). |
| GNE_HEMI_NFE | int? |  | Hemizygous count (NFE). |
| GNE_AN_OTH | int? |  | Allele number (OTH). |
| GNE_HET_OTH | int? |  | Heterozygous count (OTH). |
| GNE_HOM_OTH | int? |  | Homozygous count (OTH). |
| GNE_AF_OTH | double? |  | Allele frequency (OTH). |
| GNE_HEMI_OTH | int? |  | Hemizygous count (OTH). |
| GNE_AN_SAS | int? |  | Allele number (SAS). |
| GNE_HET_SAS | int? |  | Heterozygous count (SAS). |
| GNE_HOM_SAS | int? |  | Homozygous count (SAS). |
| GNE_AF_SAS | double? |  | Allele frequency (SAS). |
| GNE_HEMI_SAS | int? |  | Hemizygous count (SAS). |
| GNE_AN_Ctrl | int? |  | Allele number (controls). |
| GNE_HET_Ctrl | int? |  | Heterozygous count (controls). |
| GNE_HOM_Ctrl | int? |  | Homozygous count (controls). |
| GNE_AF_Ctrl | double? |  | Allele frequency (controls). |
| GNE_HEMI_Ctrl | int? |  | Hemizygous count (controls). |
| GNE_FLT | string |  | gnomAD exomes filter/status flag. |

### gnomAD Genomes (GNG\_*)

| Field | Type | Notes | Description |
|------|------|------|-------------|
| GNG_AN_Adj | int? |  | gnomAD genomes adjusted allele number. |
| GNG_AC_Het | int? |  | gnomAD genomes heterozygous allele count. |
| GNG_AC_Hom | int? |  | gnomAD genomes homozygous allele count. |
| GNG_AF | double? |  | gnomAD genomes allele frequency. |
| GNG_HEMI | int? |  | gnomAD genomes hemizygous count. |
| GNG_AN_AMR | int? |  | Allele number (AMR). |
| GNG_HET_AMR | int? |  | Heterozygous count (AMR). |
| GNG_HOM_AMR | int? |  | Homozygous count (AMR). |
| GNG_AF_AMR | double? |  | Allele frequency (AMR). |
| GNG_HEMI_AMR | int? |  | Hemizygous count (AMR). |
| GNG_AN_AFR | int? |  | Allele number (AFR). |
| GNG_HET_AFR | int? |  | Heterozygous count (AFR). |
| GNG_HOM_AFR | int? |  | Homozygous count (AFR). |
| GNG_AF_AFR | double? |  | Allele frequency (AFR). |
| GNG_HEMI_AFR | int? |  | Hemizygous count (AFR). |
| GNG_AN_ASJ | int? |  | Allele number (ASJ). |
| GNG_HET_ASJ | int? |  | Heterozygous count (ASJ). |
| GNG_HOM_ASJ | int? |  | Homozygous count (ASJ). |
| GNG_AF_ASJ | double? |  | Allele frequency (ASJ). |
| GNG_HEMI_ASJ | int? |  | Hemizygous count (ASJ). |
| GNG_AN_EAS | int? |  | Allele number (EAS). |
| GNG_HET_EAS | int? |  | Heterozygous count (EAS). |
| GNG_HOM_EAS | int? |  | Homozygous count (EAS). |
| GNG_AF_EAS | double? |  | Allele frequency (EAS). |
| GNG_HEMI_EAS | int? |  | Hemizygous count (EAS). |
| GNG_AN_FIN | int? |  | Allele number (FIN). |
| GNG_HET_FIN | int? |  | Heterozygous count (FIN). |
| GNG_HOM_FIN | int? |  | Homozygous count (FIN). |
| GNG_AF_FIN | double? |  | Allele frequency (FIN). |
| GNG_HEMI_FIN | int? |  | Hemizygous count (FIN). |
| GNG_AN_NFE | int? |  | Allele number (NFE). |
| GNG_HET_NFE | int? |  | Heterozygous count (NFE). |
| GNG_HOM_NFE | int? |  | Homozygous count (NFE). |
| GNG_AF_NFE | double? |  | Allele frequency (NFE). |
| GNG_HEMI_NFE | int? |  | Hemizygous count (NFE). |
| GNG_AN_OTH | int? |  | Allele number (OTH). |
| GNG_HET_OTH | int? |  | Heterozygous count (OTH). |
| GNG_HOM_OTH | int? |  | Homozygous count (OTH). |
| GNG_AF_OTH | double? |  | Allele frequency (OTH). |
| GNG_HEMI_OTH | int? |  | Hemizygous count (OTH). |
| GNG_AN_SAS | int? |  | Allele number (SAS). |
| GNG_HET_SAS | int? |  | Heterozygous count (SAS). |
| GNG_HOM_SAS | int? |  | Homozygous count (SAS). |
| GNG_AF_SAS | double? |  | Allele frequency (SAS). |
| GNG_HEMI_SAS | int? |  | Hemizygous count (SAS). |
| GNG_AN_Ctrl | int? |  | Allele number (controls). |
| GNG_HET_Ctrl | int? |  | Heterozygous count (controls). |
| GNG_HOM_Ctrl | int? |  | Homozygous count (controls). |
| GNG_AF_Ctrl | double? |  | Allele frequency (controls). |
| GNG_HEMI_Ctrl | int? |  | Hemizygous count (controls). |
| GNG_FLT | string |  | gnomAD genomes filter/status flag. |
| GNG_AC | int? |  | gnomAD genomes allele count (overall). |
| GNG_AN | int? |  | gnomAD genomes allele number (overall). |

---

## Additional Annotation / Scoring Fields (as provided)

| Field | Type | Notes | Description |
|------|------|------|-------------|
| MM_AF | double? |  | Internal/curated allele frequency (MM source). |
| MM_Disease | string |  | Disease label tied to MM source. |
| MM_Locus | string |  | Locus/region label tied to MM source. |
| CV_ID | string |  | ClinVar/internal cross-reference identifier. |
| CV_Data | string |  | ClinVar/internal payload or summary data. |
| CVR_AF | double? |  | Frequency field associated with CVR source. |
| CS_ACC | string |  | Clinical source accession identifier. |
| ClinVar | string |  | ClinVar clinical significance label. |
| ClinVarAcc | string |  | ClinVar accession identifier. |
| ClinVarInd | string |  | ClinVar condition/indication text. |
| ClinVarAccInd | string |  | ClinVar condition/indication accession. |
| AdaScore | double? |  | SpliceAI/ADA-style score (if applicable). |
| RfScore | double? |  | Random-forest/splice predictor score (if applicable). |
| AcmgCS | string |  | ACMG classification string. |
| Rmsk | string |  | RepeatMasker annotation label (overlap). |
| HGMD | string |  | HGMD classification string. |
| HGMDPubID | string |  | HGMD publication/reference ID. |
| INT_WES_AF | double? |  | Internal WES cohort allele frequency. |
| INT_WGS_AF | double? |  | Internal WGS cohort allele frequency. |
| MMC | int? |  | Internal MM classification/code. |
| MMID | string |  | Internal MM identifier. |
| VersionSetNumber | int |  | Annotation/version set number. |
| INT_DOMAIN | string |  | Internal protein domain/region label. |
| MetaSVM | double? |  | MetaSVM score. |
| RevelScore | double? |  | REVEL score. |
| TRIDEXT | string |  | Extended transcript identifier. |
| GeneData | string |  | Serialized/embedded gene annotation payload. |
| CADDR | double? |  | CADD raw score. |
| CADDP | double? |  | CADD PHRED-scaled score. |
| SAIS | double? |  | Splicing AI score (S). |
| SAIF | string |  | Splicing AI flag/classification. |
| ManeStatus | byte? |  | MANE transcript status flag. |
| LV2_CNT | int? |  | Level-2 annotation count (source-specific). |
| LV2_ID | string |  | Level-2 annotation identifier. |
| AM_Score | double? |  | AlphaMissense score (if applicable). |
| AM_Class | string |  | AlphaMissense class/label (if applicable). |
| GN4E_AN | int? |  | gnomAD v4 exomes allele number. |
| GN4E_Het | int? |  | gnomAD v4 exomes heterozygous count. |
| GN4E_Hom | int? |  | gnomAD v4 exomes homozygous count. |
| GN4E_AF | double? |  | gnomAD v4 exomes allele frequency. |
| GN4E_Hemi | int? |  | gnomAD v4 exomes hemizygous count. |
| GN4E_FLT | string |  | gnomAD v4 exomes filter/status flag. |
| GN4G_AN | int? |  | gnomAD v4 genomes allele number. |
| GN4G_Het | int? |  | gnomAD v4 genomes heterozygous count. |
| GN4G_Hom | int? |  | gnomAD v4 genomes homozygous count. |
| GN4G_AF | double? |  | gnomAD v4 genomes allele frequency. |
| GN4G_Hemi | int? |  | gnomAD v4 genomes hemizygous count. |
| GN4G_FLT | string |  | gnomAD v4 genomes filter/status flag. |
| CLINVAR_Rs | int? |  | ClinVar-associated rsID as numeric (if provided). |
| COLOR_AF | double? |  | Internal “COLOR” source allele frequency. |
| COLOR_AC | int? |  | Internal “COLOR” source allele count. |
| COLOR_AN | int? |  | Internal “COLOR” source allele number. |
| COLOR_Hom | int? |  | Internal “COLOR” source homozygous count. |
| COLOR_Het | int? |  | Internal “COLOR” source heterozygous count. |
| COLOR_Hemi | int? |  | Internal “COLOR” source hemizygous count. |
| Max_AF | double |  | Maximum allele frequency across available population sources. |
| Gene | string |  | Gene symbol. |
| AA | string |  | Protein amino acid change (short form). |
| HGVSP | string |  | HGVS protein notation. |
| HGVSC | string |  | HGVS coding notation. |
| EFFECT | string |  | Functional consequence term. |
| IMPACT | string |  | Impact/severity category. |
| CODON | string |  | Codon-level change annotation. |
| TRID | string |  | Transcript ID used for consequence assignment. |
| EXID | int? |  | Exon number (if applicable). |
| NumExons | int? |  | Number of exons for the transcript. |

---

# Structural Variant (SV) Data Model

## SV Fields

| Field | Type | Notes | Description |
|------|------|------|-------------|
| Chr | string |  | Chromosome of the SV. |
| PosStart | int |  | Start coordinate of the SV. |
| PosEnd | int |  | End coordinate of the SV. |
| Len | int? |  | SV length in base pairs. |
| CopyNumber | double? |  | Estimated copy number (CNV context). |
| Effect | string |  | SV effect/consequence label. |
| PL | double? |  | Phred-scaled likelihood/quality metric. |
| HaploInsfIdxCount | int? |  | Count/metric related to haploinsufficiency index (source-specific). |
| CnvScore | double? |  | CNV score/confidence metric. |
| GT | string |  | Genotype call for the SV. |
| ChrEnd | string |  | Chromosome of the end breakpoint (if translocation). |
| REF | string |  | Reference allele representation. |
| ALT | string |  | Alternate allele representation. |
| DGV_ID | string |  | DGV identifier. |
| DGV_AF | double? |  | DGV allele frequency. |
| DGV_AC | int? |  | DGV allele count. |
| DGV_AN | int? |  | DGV allele number. |
| DgvG_ID | string |  | DGV (genome) identifier (source-specific). |
| DgvG_AF | double? |  | DGV (genome) allele frequency. |
| DgvG_AC | int? |  | DGV (genome) allele count. |
| DgvG_AN | int? |  | DGV (genome) allele number. |
| GD_AN | int? |  | gnomAD SV allele number. |
| GD_AF | double? |  | gnomAD SV allele frequency. |
| GD_N_HET | int? |  | gnomAD SV heterozygous count. |
| GD_N_HOM | int? |  | gnomAD SV homozygous count. |
| GD_ID | string[] |  | gnomAD SV IDs. |
| GD_AC | int? |  | gnomAD SV allele count. |
| GD_N_HEM | int? |  | gnomAD SV hemizygous count. |
| GD_FILTER | string |  | gnomAD SV filter/status flag. |
| GD_CNV_AC | string |  | CNV allele count representation (source-specific). |
| Repeat | string |  | Overlapping repeat element annotation. |
| RmskPercent | double? |  | Percent overlap with RepeatMasker. |
| RangeStart | int? |  | Optional start of a sub-range/interval. |
| RangeEnd | int? |  | Optional end of a sub-range/interval. |
| LookupKey | string |  | Internal lookup key used for joins/indexing. |
| ClinVarAcc | string |  | ClinVar accession for SV (if present). |
| ClinVar | string |  | ClinVar clinical significance label. |
| Cyt_Regions | string[] |  | Cytogenetic bands/regions overlapped. |
| GNG_AF | double? |  | gnomAD genomes allele frequency (SV context). |
| GNG_AC | int? |  | gnomAD genomes allele count (SV context). |
| GNG_AN_Adj | int? |  | gnomAD genomes adjusted allele number (SV context). |
| GNG_AC_Het | int? |  | gnomAD genomes heterozygous count (SV context). |
| GNG_AC_Hom | int? |  | gnomAD genomes homozygous count (SV context). |
| GNG_HEMI | int? |  | gnomAD genomes hemizygous count (SV context). |
| GNG_AF_Ctrl | double? |  | gnomAD genomes control AF (SV context). |
| GNG_AC_Ctrl | int? |  | gnomAD genomes control AC (SV context). |
| GNG_AN_Ctrl | int? |  | gnomAD genomes control AN (SV context). |
| GNG_HET_Ctrl | int? |  | gnomAD genomes control HET count (SV context). |
| GNG_HOM_Ctrl | int? |  | gnomAD genomes control HOM count (SV context). |
| GNG_HEMI_Ctrl | int? |  | gnomAD genomes control HEMI count (SV context). |
| GNG_FLT | string |  | gnomAD genomes filter/status (SV context). |
| OMSV_Evidence | string |  | Evidence descriptor for SV call (source-specific). |
| CG_HaploScore | int? |  | ClinGen haploinsufficiency score (if mapped). |
| CG_HaploId | string |  | ClinGen haploinsufficiency identifier. |
| CG_TriploScore | int? |  | ClinGen triplosensitivity score (if mapped). |
| CG_TriploId | string |  | ClinGen triplosensitivity identifier. |
| Allele | byte? |  | Alternate allele index. |
| PhaseBlock | int? |  | Phasing block identifier (if applicable). |
| DEPTH | int? |  | Read depth supporting SV locus. |
| DP2_REF | int? |  | Reference-supporting reads (2-field DP format). |
| DP2_ALT | int? |  | Alternate-supporting reads (2-field DP format). |
| CAMO | double? |  | Source-specific SV scoring metric (CAMO). |
| DARK | double? |  | Source-specific SV scoring metric (DARK). |
| ROH_SCORE | double? |  | Run-of-homozygosity score (if applicable). |
| AltPercent | double? |  | Fraction/percent of supporting ALT evidence. |
| AcmgCS | string |  | ACMG classification for the SV. |
| COLOR_AF | double? |  | Internal “COLOR” source allele frequency. |
| COLOR_AC | int? |  | Internal “COLOR” source allele count. |
| COLOR_AN | int? |  | Internal “COLOR” source allele number. |
| COLOR_Het | int? |  | Internal “COLOR” source heterozygous count. |
| COLOR_Hom | int? |  | Internal “COLOR” source homozygous count. |
| COLOR_Hemi | int? |  | Internal “COLOR” source hemizygous count. |
| Max_AF | double |  | Maximum allele frequency across available SV sources. |

---

## Query Format

The query language is a Boolean expression where:

- Each field must use an `it.` prefix (e.g., `it.AltPercent`)
- Equality is `==` (not `=`)
- Not equal is `!=`
- Comparisons: `>`, `<`, `>=`, `<=`
- Logical operators: `&&`, `||`


### Examples

```text
it.AltPercent >= 20
it.GT == "HET" && it.Max_AF < 0.01
it.FILTER == "PASS" && it.Gene == "SCN1A"
