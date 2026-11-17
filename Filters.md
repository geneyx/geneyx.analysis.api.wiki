# AllFilters

| Category | FIELD | KEYWORD | DESCRIPTION | TYPE | Example | QUERY | Query DATA |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TAGS | TAGS | #LOCAL_TAGS | Local tags are annotations made on the variant level by the user. https: | String | MyTag | `#LOCAL_TAGS && #LOCAL_TAGS.includes('MyTag')` |  |
|  | POS | #POS | Position | Integer | 69063 | `#POS==69063` |  |
|  |  | #CHRPOS | Chromosome:Position | String | '1:69063' | `#CHRPOS== '1:69063'` |  |
| GENE | GENE | #GENE | Gene Name | String |  | `data[#Gene]=== true` | `{"BRCA1":true,"BRCA2":true,"TNNC1":true}` |
|  | GENE | #IS_PAR_GENE | This filter indicates whether the gene is a psuedoautosomal region. | Boolean |  | `#IS_PAR_GENE, !#IS_PAR_GENE` |  |
|  | GENE | #IS_IMPRINT_GENE | This filter indicates whether the gene is imprinted, meaning it exhibits parent-of-origin specific expression. | Boolean |  | `#IS_IMPRINT_GENE, !#IS_IMPRINT_GENE` |  |
|  | GENE | #IMPRINT_GENE_STATUS | This filter represents the status of the imprinting for a specific gene, describing whether the gene is actively imprinted or not. | String |  | `#IMPRINT_GENE_STATUS && #IMPRINT_GENE_STATUS != 'Predicted' && #IMPRINT_GENE_STATUS != 'Imprinted'` |  |
|  | GENE | #IMPRINT_GENE_EXPRESSED_ALLELE | This filter specifies which allele (either maternal or paternal) is expressed in the imprinted gene, highlighting the parent-of-origin effect. | String |  | `#IMPRINT_GENE_EXPRESSED_ALLELE && #IMPRINT_GENE_EXPRESSED_ALLELE != 'Paternal' && #IMPRINT_GENE_EXPRESSED_ALLELE != 'Maternal'` |  |
|  | GENE | #IS_PSEUDO_GENE | This filter identifies whether the gene is a pseudogene, which is a non-functional segment of DNA that resembles a functional gene. | Boolean |  | `#IS_PSEUDO_GENE , !#IS_PSEUDO_GENE` |  |
|  | GENE | #IS_GENE_HAS_PARALOG | This filter indicates whether the gene has paralogs, which are genes that are related by duplication within the genome. | Boolean |  | `#IS_GENE_HAS_PARALOG, !#IS_GENE_HAS_PARALOG` |  |
| GENOMIC AND GENETIC DATA | REF | #REF | Reference Allele | String | 'A' | `#REF=='A'` |  |
| GENOMIC AND GENETIC DATA | ALT | #ALT | Alternate Allele | String | 'T' | `#ALT=='T'` |  |
| GENOMIC AND GENETIC DATA | AA | #AA | Amino Acid | String | 'M289T' | `#AA=='M289T'` |  |
| GENOMIC AND GENETIC DATA | HGVS | #HGVSC | Representation of the variant in HGVS c. (Human Genome Variation Society chromosome) nomenclature | String | 'c.6390C>T' | `#HGVS=='c.6390C>T'` |  |
| GENOMIC AND GENETIC DATA | ZYG | #GT | Genotype Proband | String | 'HET', 'HOM', 'HEM','REF' | `#GT=='HET'` |  |
| GENOMIC AND GENETIC DATA | REFSEQ | #REFSEQ | The transcript ID(s) relevant to the effect on the protein. This track contains RefSeq Gene transcripts annotated by the NCBI Homo sapiens Annotation Release. | String | 'NM_001458.5' | `#REFSEQ=='NM_001385640.1'` |  |
| GENOMIC AND GENETIC DATA | MANE SELECT | #MANE | MANE (Matched Annotation from NCBI and EMBL-EBI) transcripts are a set of standardized, high-quality transcript sequences that aim to provide a consistent reference for functional annotation of human genes. MANE transcripts are generated collaboratively by the National Center for Biotechnology Information (NCBI) and the European Bioinformatics Institute (EMBL-EBI). | String | 0: "Select", 1: "PlusClinical", 2: "NoManeCan", 3: "NoMane" | `#MANE=='Select'` |  |
| GENOMIC AND GENETIC DATA | SPLICE DISTAL | #SPLICE_DISTAL | SPLICE_DISTAL refers to a splicing event occurring at the distal end of an intron during RNA splicing. | Integer | 10.0 | `#SPLICE_DISTAL>10` |  |
| GENOMIC AND GENETIC DATA | CODON | #CODON | Codon change | String | 'tCg/tTg' | `#CODON=='tCg/tTg'` |  |
| GENOMIC AND GENETIC DATA | DBSNP | #RS_NUMBER | Known identifier (dbSNP RSID) | String | 'rs746751083' | `#RS_NUMBER=='rs5790867'` |  |
| GENOMIC AND GENETIC DATA | DBSNP VERSION | #DBVER | The earliest dbSNP version which included the variant | Integer | 144 | `#DBVER>144` |  |
| ASSOCIATED SAMPLES |  | #FATHER_GT | Genotype of Father | String | 'HET', 'HOM', 'HEM','REF' | `#FATHER_GT=='HET'` |  |
| ASSOCIATED SAMPLES |  | #MOTHER_GT | Genotype of Mother | String | 'HET', 'HOM', 'HEM','REF' | `#MOTHER_GT=='HET'` |  |
| ACMG | ACMG | #ACMG | ACMG Classification, *DOES NOT WORK ON FAST TRACK | String | 'Pathogenic', 'Likely Pathogenic', 'Variant of Unknown Significance', 'Likely Benign', 'Benign' | `#ACMG=='Pathogenic'` |  |
| ACMG |  | #ACMG.includes | ACMG includes will capture all values that are associated with the value. *DOES NOT WORK ON FAST TRACK | String | 'Pathogenic', 'Likely Pathogenic', 'Variant of Unknown Significance', 'Likely Benign', 'Benign' | `#ACMG.includes('Pathogenic')` | `*Will capture Likely Pathogenic as well` |
| ACMG |  | #ACMGLEVEL | The ACMG class level in number, *SHOULD NOT BE USED ON FASTTRACK | integer | "Benign': 1,'Likely benign': 2,'Uncertain significance': 3,'Likely pathogenic': 4,'Pathogenic': 5" | `#ACMGLEVEL==1` |  |
| ACMG | DOM/REC | #ACMG_REC_DOM_LEVEL | The MAX acmg level between REC/DOM | integer | "Benign': 1,'Likely benign': 2,'Uncertain significance': 3,'Likely pathogenic': 4,'Pathogenic': 5" | `#ACMG_REC_DOM_LEVEL>1` |  |
| ACMG | ACMG_REC_LEVEL | #ACMG_REC_LEVEL | ACMG level for Recessive mode of inheritance |  | "Benign': 1,'Likely benign': 2,'Uncertain significance': 3,'Likely pathogenic': 4,'Pathogenic': 5" | `#ACMG_REC_LEVEL>3` |  |
| ACMG | ACMG_DOM_LEVEL | #ACMG_DOM_LEVEL | ACMG level for Dominant mode of inheritance |  | "Benign': 1,'Likely benign': 2,'Uncertain significance': 3,'Likely pathogenic': 4,'Pathogenic': 5" | `#ACMG_DOM_LEVEL>3` |  |
| VARIANT CALLING Q&R | Q&R | #QR_Score | "Classifies calls by quality. Low = coverage < 10x and GQ < 15; Med = coverage < 20x and GQ < 50; High = coverage >20x and GQ = 50." | Integer | 'High:2', 'Med:1', 'Low:0' | `#QR_Score==2` | `*Will capture High` |
| VARIANT CALLING Q&R | DEPTH | #DEPTH | Read depthÂ (total reads) | Integer | 50 | `#DEPTH>50` |  |
| VARIANT CALLING Q&R | DP2 | #DP2_ALT | Alternate Allele Read Depth | Integer | 12.0 | `#DP2_ALT>10` |  |
| VARIANT CALLING Q&R | %ALT | #ALT_PERCENT | The percentage of reads showingÂ the alternative alleleÂ | Integer | 48.50 | `#ALT_PERCENT>48.50` |  |
| VARIANT CALLING Q&R | GQ | #GQ | Genotype Quality | Integer | 50 | `#GQ>50` |  |
| VARIANT CALLING Q&R | FILTER | #FILTER | Quality filter status based on the variant caller | String | 'PASS' | `#FILTER=='PASS'` |  |
| CLINICAL EVIDENCE | PHENO | #PHENO | Phenotype score | Integer |  | `#PHENO>0` |  |
| CLINICAL EVIDENCE | MATCHED COUNT | #MATCHED_PHENO_CNT | Number of matched phenotypes | integer |  | `#MATCHED_PHENO_CNT>1` |  |
| CLINICAL EVIDENCE | CLINVAR | #CV_CLINSIG | The ClinVar database from NCBI | String | 'Pathogenic', 'Likely Pathogenic', 'Variant of Unknown Significance', 'Likely Benign', 'Benign' | `#CV_CLINSIG=='Pathogenic'` |  |
| CLINICAL EVIDENCE | CLINVAR | #CV_RS | The ClinVar database Review Status from NCBI | Integer | '1', '2', '3', '4' | `#CV_RS>='4'` |  |
| CLINICAL EVIDENCE |  | #CV_CLINSIG_VALS | The ClinVar database from NCBI includes will capture all values with string | String | 'Pathogenic', 'Likely Pathogenic', 'Variant of Unknown Significance', 'Likely Benign', 'Benign' | `#CV_CLINSIG_VALS==('LikelyPathogenic')` |  |
| CLINICAL EVIDENCE |  | #CV_CLINSIG_VALS.includes | The ClinVar database from NCBI includes will capture all values with string | String | 'Pathogenic', 'Likely Pathogenic', 'Variant of Unknown Significance', 'Likely Benign', 'Benign' | `#CV_CLINSIG_VALS.includes('Pathogenic')` | `*Will capture Likely Pathogenic as well` |
| CLINICAL EVIDENCE |  | #CV_MAX_VAL | The max ClinVar classification value | Integer | 'Pathogenic': 100, 'Pathogenic/Likely_pathogenic': 97, 'PathogenicLowPenetrance': 95, 'Pathogenic/Likely pathogenic': 95, 'PathogenicLikelyPathogenic': 95, 'Pathogenic/Likely_risk_allele': 93, 'Likely pathogenic': 90, 'LikelyPathogenic': 90, 'LikelyPathogenicLowPenetrance': 85, 'Conflicting interpretations of pathogenicity': 80, 'ConflictingInterpretation': 80, 'ConflictingInterpretations': 80, 'Uncertain significance': 70, 'UncertainSignificance': 70, 'LowPenetrance': 65, 'risk factor': 60, 'RiskFactor': 60, 'EstablishedRiskAllele': 60, 'Likely_risk_allele': 55, 'UncertainRiskAllele': 51, 'drug response': 50, 'DrugResponse': 50, 'affects': 48, 'Affects': 48, 'association': 45, 'Association': 45, 'Protective': 43, 'protective': 43, 'other': 44, 'Other': 44, 'not provided': 46, 'NotProvided': 46, 'None': 42, 'Likely benign': 40, 'LikelyBenign': 40, 'Benign/Likely_benign': 35, 'BenignLikelyBenign': 35, 'Benign': 30 | `#CV_MAX_VAL>80` |  |
| CLINICAL EVIDENCE | OMIM INHERITANCE | #OMIM_GENE_ABBR | OMIM  is a comprehensive, authoritative compendium of human genes and genetic phenotypes that is freely available and updated daily. OMIM is authored and edited at the McKusick-Nathans Institute of Genetic Medicine, Johns Hopkins University School of Medicine, under the direction of Dr. Ada Hamosh. Its official home is omim.org. This track displays inheritance information. Includes: Autosomal Dominant (AD), Autosomal Recessive (AR), Multifactorial (MG), Somatic Mutation (SO). | string | AR, AD, MG, O, SO, UN, XL | `#OMIM_GENE_ABBR=='AR'` |  |
| CLINICAL EVIDENCE |  | #OMIM_GENE_ABBR.includes | OMIM  is a comprehensive, authoritative compendium of human genes and genetic phenotypes that is freely available and updated daily. OMIM is authored and edited at the McKusick-Nathans Institute of Genetic Medicine, Johns Hopkins University School of Medicine, under the direction of Dr. Ada Hamosh. Its official home is omim.org. This track displays inheritance information. Includes: Autosomal Dominant (AD), Autosomal Recessive (AR), Multifactorial (MG), Somatic Mutation (SO). | string | AR, AD, MG, O, SO, UN, XL | `#OMIM_GENE_ABBR.includes('AR')` |  |
| CLINICAL EVIDENCE | GENE_RECORDS_COUNT | #GENE_RECORDS_COUNT | Total number of records in OMIM, DECIPHER, Orphanet, SFARI, and ClinGen. | Integer | 1.0 | `#GENE_RECORDS_COUNT>1` |  |
| CLINICAL EVIDENCE | CIVIC | #CIVIC | CIViC is an open-access, community-driven web resource for the clinical interpretation of variants in cancer. It aims to facilitate precision medicine by providing an educational platform for disseminating knowledge and fostering active discussions on the clinical significance of cancer genome alterations. The information includes the CIViC Evidence ID (EID), Disease, and Drugs associated with the variant. | String | A,B,C,D | `#CIVIC && #CIVIC==='B' or #CIVIC && #CIVIC.startsWith('B')` |  |
| CLINICAL EVIDENCE | PUBS | #MM | MasterMind Document Count | Integer | 11 | `#MM>11` |  |
| CLINICAL EVIDENCE | LitVar2 | #LV2_CNT | LitVar2 Count |  | 5.0 | `#LV2_CNT>5` |  |
| CLINICAL EVIDENCE | LitVar2 | #LV2_SCORE | LitVar2 log-score, with max of 25,000 | Integer | 5.0 | `#LV2_SCORE>5` |  |
| IN HOUSE | AF (%) | #LOCAL_AF | The allele frequency of the variant in all samples of the curreThe allele frequency of the variant in all the samples of the current account. | Integer | 10.0 | `#LOCAL_AF<10` |  |
| IN HOUSE | #LOCAL HET | #LOCAL_HET | The count of samples with this heterozygous variant in this account. | Integer | 0 | `#LOCAL_HET<0` | `*If missing, it will be filtered out. Would need !#LOCAL_HET to capture missing` |
| IN HOUSE | #LOCAL HOM | #LOCAL_HOM | The count of samples with this homozygous variant in this account. | Integer | 0 | `#LOCAL_HOM<0` | `*If missing, it will be filtered out. Would need !#LOCAL_HOM to capture missing` |
| IN HOUSE | #LOCAL HEM | #LOCAL_HEM | The count of samples with this hemizygous variant in this account. | Integer | 0 | `#LOCAL_HEM<0` | `*If missing, it will be filtered out. Would need !#LOCAL_HEM to capture missing` |
| Matched CNV/SVS | CNVS/SVS | #SV_VARS | Total number of copy number variants or structural variants overlapping this position | Integer | 1.0 | `#SV_VARS>1` |  |
| Matched CNV/SVS | D-CNVS/SVS | #SV_DEL_VARS | Total number of copy number variants or structural variants overlapping this position that are predicted to be damaging. CNV events predicted to be damaging include events that overlap exons and exhibit an allele frequency below 5%. | Integer | 1.0 | `#SV_DEL_VARS>1` |  |
| EFFECT & PREDICTION | EFFECT | #EFFECT | The effect of the variant on the protein (including splicing effects) | String | 'Downstream','Exon','Exon, Splice Site region','Frameshift','Frameshift, Intron, Splice site donor','Splice site region','Frameshift, Nonsense','Frameshift, Splice site','Frameshift, Stop readthrough','Inframe indel','Inframe indel, Splice site region','Intergenic','Intron','Intron, Splice site acceptor','Intron, Splice site donor','Intron, Splice site region','Missense','Missense + Inframe indel','Missense, Splice site region','Nonsense','Synonymous','Splice site region','Splice site region, nonsynonymous','Splice site region, synonymous','Start gained','Start gained, UTR','Start lost','Stop change','Stop readthrough','UTR_3_Prime','UTR_5_Prime','Upstream' | `#EFFECT=='Missense'` |  |
| EFFECT & PREDICTION |  | #EFFECT.includes | The effect of the variant on the protein (including splicing effects) | String | 'Downstream','Exon','Exon, Splice Site region','Frameshift','Frameshift, Intron, Splice site donor','Splice site region','Frameshift, Nonsense','Frameshift, Splice site','Frameshift, Stop readthrough','Inframe indel','Inframe indel, Splice site region','Intergenic','Intron','Intron, Splice site acceptor','Intron, Splice site donor','Intron, Splice site region','Missense','Missense + Inframe indel','Missense, Splice site region','Nonsense','Synonymous','Splice site region','Splice site region, nonsynonymous','Splice site region, synonymous','Start gained','Start gained, UTR','Start lost','Stop change','Stop readthrough','UTR_3_Prime','UTR_5_Prime','Upstream' | `#EFFECT.includes('Missense')` | `* Will capture all values with Missense` |
| EFFECT & PREDICTION | SEV | #SEVERITY | Severity (High, Med, Low) of the impact on the protein based on the Effect and, in case of missense, the predicted damage to the protein. | String | 'Low:0', 'Med:1', 'High:2' | `#SEVERITY=='2'` |  |
| EFFECT & PREDICTION | CADD(PHRED) | #CADD_PHRED | "Combined Annotation Dependent Depletion (CADD) is a tool for scoring the deleteriousness of single nucleotide variants as well as insertion/deletion variants in the human genome. CADD scores are computed for all SNVs and approximately 20 million known insertions/deletions. PHRED-scaled scores range from 1 to 99 and are based on the rank of each variant relative to all possible 8.6 billion substitutions in the human reference genome. For example, reference genome single nucleotide variants in the 10th percentile of CADD scores are assigned a PHRED score of 10, the top 1% a PHRED score of 20, the top 0.1% a PHRED score of 30, and so on." | Integer | "1-99" | `#CADD_PHRED>10` |  |
| EFFECT & PREDICTION | Alpha Missense | #AM_SCORE | AlphaMissense (published here PMID: 37733863) is a predictive model that generates pathogenicity scores for single nucleotide missense variants in human protein-coding genes. The predictions cover a vast number of possible variants (71 million) across approximately 19,000 genes. The pathogenicity scores provided by AlphaMissense range from 0 to 1 and can be interpreted as the predicted probability of a variant being clinically pathogenic. Higher scores suggest a higher likelihood of the variant contributing to a clinical condition. This annotation can be seen in the Effect&Prediction column. | Integer |  | `#AM_SCORE>0.38` |  |
| EFFECT & PREDICTION | CADD(RAW) | #CADD_RAW | Raw CADD scores come straight from the Support Vector Machine model. These values have no absolute unit of meaning. However, raw values do have relative meaning, with higher values indicating that a variant is more likely to be simulated and therefore more likely to have deleterious effects. | Integer | N/A | `#CADD_RAW>2.3` |  |
| EFFECT & PREDICTION | pLI | #pLI | pLI stands for "probability of being loss-of-function intolerant." It's a metric used in genetics to assess how likely a gene is to tolerate loss-of-function mutations without causing significant harm. Genes with high pLI scores are less likely to tolerate such mutations, meaning they are more essential for normal cellular function. On the other hand, genes with low pLI scores are more tolerant to mutations and are often less critical for basic cellular processes. | Integer | "0-1" | `#PLI >= 0.8` |  |
| EFFECT & PREDICTION | GN4T pLI | #GN4T_PLI | gnomAD v4 pLI (probability of being loss-of-function intolerant), calculated per transcript. Values range from 0 to 1; higher values (e.g. ≥0.9) indicate the transcript is less tolerant to loss-of-function variants. | Float | "0-1" | `#GN4T_PLI>=0.9` |  |
| EFFECT & PREDICTION | Z-Score | #ZSCORE | gnomAD missense Z-score: a constraint metric measuring how intolerant a gene is to missense variation by comparing observed vs. expected missense variant counts. Higher (positive) values indicate stronger constraint; Z ≥ 3.09 is commonly used as a threshold for missense intolerance. | Float | N/A | `#ZSCORE>3.09` |  |
| EFFECT & PREDICTION | LOEUF | #LOEUF | LOEUF (loss-of-function observed/expected upper bound fraction): a gnomAD constraint metric for intolerance to loss-of-function variation. Lower values indicate stronger constraint; values below 0.35 (gnomAD v2) or 0.6 (gnomAD v4) are commonly used to flag LoF-intolerant genes. | Float | N/A | `#LOEUF<0.6` |  |
| EFFECT & PREDICTION | REVEL | #REVEL_SCORE | Rare Exome Variant Ensemble Learner (REVEL) is an ensembl method for predicting the pathogenicity of missense variants based on a combination of scores from 13 individual tools: MutPred, FATHMM v2.3, VEST 3.0, PolyPhen-2, SIFT, PROVEAN, MutationAssessor, MutationTaster, LRT, GERP++, SiPhy, phyloP, and phastCons. | Integer | "0-1" | `#REVEL_SCORE>0.5` |  |
| EFFECT & PREDICTION | SPLICE-AI | #SAIS | SpliceAI is a deep neural network that accurately predicts splice junctions from an arbitrary pre-mRNA transcript sequence, enabling precise prediction of noncoding genetic variants that cause cryptic splicing. In the paper, Jaganathan et al 2019, a detailed characterization is provided for 0.2 (high recall), 0.5 (recommended), and 0.8 (high precision) cutoffs. | Integer | "0-1" | `#SAIS>0.5` |  |
| EFFECT & PREDICTION | PHYLOP | #PHYLOP | PhyloP (phylogenetic p-values) conservation score based on the multiple alignments of 20 mammalian genomes (including human). The larger the score, the more conserved the site. | Integer | N/A | `#PHYLOP>0` |  |
| EFFECT & PREDICTION | GERP NR | #GERP_NR | Genomic Evolutionary Rate Profiling Neutral Rate (GERP NR) is a method for producing position-specific estimates of evolutionary constraint using maximum likelihood evolutionary rate estimation. | Integer | 1 | `#GERP_NR>1` |  |
| EFFECT & PREDICTION | GERP RS | #GERP_RS | Genomic Evolutionary Rate Profiling Rejected Substitutions (GERP NR) is a method for producing position-specific estimates of evolutionary constraint using maximum likelihood evolutionary rate estimation. | Integer | 1 | `#GERP_RS>1` |  |
| EFFECT & PREDICTION | LRT PRED | #LRT_PRED | Likelihood Ratio Test (LRT) prediction, (P)athogenic, (D)eleterious, N(eutral) or U(nknown). | String | 'D','N','U','P' | `#LRT_PRED=='D'` |  |
| EFFECT & PREDICTION | MUTTASTER | #MUTATIONTASTER_PRED | MutationTaster is a computational tool used for predicting the functional consequences of genetic variants, particularly single nucleotide variants (SNVs). It analyzes various features of a variant, including its location within the gene, conservation across species, and potential impact on protein structure and function. The prediction provided by MutationTaster typically falls into one of several categories: Disease causing automatic, indicating the variant is likely pathogenic based on automated computational analysis; Disease causing, suggesting the variant is likely pathogenic but requires additional manual assessment; Polymorphism, indicating the variant is likely benign or not associated with disease; Polymorphism automatic, similar to Polymorphism but based on automated assessment; and Uncertain, indicating that the impact of the variant cannot be confidently classified as either disease-causing or benign. | String | Disease causing automatic (A) Disease causing (D) Polymorphism(P) Polymorphism automatic (N) Uncertain | `#MUTATIONTASTER_PRED=='D'` |  |
| EFFECT & PREDICTION | SIFT | #SIFT_SCORE | Sort intolerated from tolerated (SIFT) scores range from 0 to 1. The smaller the score the more likely the SNP has damaging effect. Deleterious (sift<=0.05); tolerated (sift>0.05). | Integer | "0-1" | `#SIFT_SCORE>0` |  |
| EFFECT & PREDICTION | UNIPROT | #UNIPROT_ACC | The Universal Protein Resource (UniProt) is a comprehensive resource for protein sequence and annotation data. The entry is the accession of the protein. | String | 'P07602' | `#UNIPROT_ACC=='P07602'` |  |
| EFFECT & PREDICTION | ADA SCORE | #ADA_SCORE | Ensembl prediction score based on ada-boost. Ranges 0 to 1. The larger the score the higher probability the scSNV will affect splicing. The suggested cutoff for a binary prediction (affecting splicing vs. not affecting splicing) is 0.6. | Integer | "0-1" | `#ADA_SCORE>0.1` |  |
| EFFECT & PREDICTION | RF SCORE | #RF_SCORE | Ensembl prediction score based on random forests. Ranges 0 to 1. The larger the score the higher probability the scSNV will affect splicing. The suggested cutoff for a binary prediction (affecting splicing vs. not affecting splicing) is 0.6. | Integer | 0.5 | `#RF_SCORE>0.5` |  |
| FREQUENCY | MAX AF(%) | #MAX_AF | Maximum observed allele frequency in 1000 Genomes, ESP and gnomAD | float | 1 | `#MAX_AF>1` |  |
| FREQUENCY | #HOM | #HOM_TOTAL | The count of samples with this homozygous allele in gnomAD | Integer | 10 | `#HOM_TOTAL<10` |  |
| FREQUENCY | #HET | #HET_TOTAL | The count of samples with this heterozygous allele in gnomAD | Integer | 2 | `#HET_TOTAL <=200` |  |
| FREQUENCY | #HEMI | #HEMI_TOTAL | The count of samples with this hemizygous allele in gnomAD | Integer | 3 | `#HEMI_TOTAL>3` |  |
| FREQUENCY | GN4E FLT | #GN4E_FLT | The gnomAD v4 Exomes FILTER status | string | PASS | `#GN4E_FLT=='PASS'` |  |
| FREQUENCY | GN4E AF | #GN4E_AF | The gnomAD v4 Exomes Allele Frequency - Global | float | .9 | `#GN4E_AF>.9` |  |
| FREQUENCY | GN4E AC | #GN4E_AC | The gnomAD v4 Exomes Allele Count - Global | Integer | 1 | `#GN4E_AC<1` |  |
| FREQUENCY | GN4E AN | #GN4E_AN | The gnomAD v4 Exomes Allele Number - Global Adjusted | Integer | 1.0 | `#GN4E_AN>1` |  |
| FREQUENCY | GN4E HET | #GN4E_HET | The gnomAD v4 Exomes Heterozygous Allele Count - Global Adjusted | Integer | 1.0 | `#GN4E_HET >1` |  |
| FREQUENCY | GN4E HOM | #GN4E_HOM | The gnomAD v4 Exomes Homozygous Allele Count - Global Adjusted | Integer | 1.0 | `#GN4E_HOM > 1` |  |
| FREQUENCY | GN4E HEMI | #GN4E_HEMI | The gnomAD v4 Exomes Hemizygous Allele Count - Global Adjusted | Integer | 1.0 | `#GN4E_HEMI >1` |  |
| FREQUENCY | GN4E NUK AF | #GN4E_NUK_AF | The gnomAD v4 Exomes Allele Frequency - non-UK Biobank subset | float | .9 | `#GN4E_NUK_AF>.9` |  |
| FREQUENCY | GN4E NUK AC | #GN4E_NUK_AC | The gnomAD v4 Exomes Allele Count - non-UK Biobank subset | Integer | 5 | `#GN4E_NUK_AC<5` |  |
| FREQUENCY | GN4E NUK AN | #GN4E_NUK_AN | The gnomAD v4 Exomes Allele Number - non-UK Biobank subset | Integer | 1000 | `#GN4E_NUK_AN>1000` |  |
| FREQUENCY | GN4E NUK HET | #GN4E_NUK_HET | The gnomAD v4 Exomes Heterozygous Allele Count - non-UK Biobank subset | Integer | 1 | `#GN4E_NUK_HET>1` |  |
| FREQUENCY | GN4E NUK HOM | #GN4E_NUK_HOM | The gnomAD v4 Exomes Homozygous Allele Count - non-UK Biobank subset | Integer | 1 | `#GN4E_NUK_HOM>1` |  |
| FREQUENCY | GN4E NUK HEMI | #GN4E_NUK_HEMI | The gnomAD v4 Exomes Hemizygous Allele Count - non-UK Biobank subset | Integer | 1 | `#GN4E_NUK_HEMI>1` |  |
| FREQUENCY | GN4G FLT | #GN4G_FLT | The gnomAD v4 Genomes FILTER status | string | PASS | `#GN4G_FLT=='PASS'` |  |
| FREQUENCY | GN4G AF | #GN4G_AF | The gnomAD v4 Genomes Allele Frequency - Global | float | .9 | `#GN4G_AF>.9` |  |
| FREQUENCY | GN4G AC | #GN4G_AC | The gnomAD v4 Genomes Allele Count - Global | Integer | 1 | `#GN4G_AC<1` |  |
| FREQUENCY | GN4G AN | #GN4G_AN | The gnomAD v4 Genomes Allele Number - Global Adjusted | Integer | 1.0 | `#GN4G_AN>1` |  |
| FREQUENCY | GN4G HET | #GN4G_HET | The gnomAD v4 Genomes Heterozygous Allele Count - Global Adjusted | Integer | 1.0 | `#GN4G_HET >1` |  |
| FREQUENCY | GN4G HOM | #GN4G_HOM | The gnomAD v4 Genomes Homozygous Allele Count - Global Adjusted | Integer | 1.0 | `#GN4G_HOM > 1` |  |
| FREQUENCY | GN4G HEMI | #GN4G_HEMI | The gnomAD v4 Genomes Hemizygous Allele Count - Global Adjusted | Integer | 1.0 | `#GN4G_HEMI >1` |  |
| FREQUENCY | GN4 UNION | #GN4_UNION_FLT | The gnomAD v4 Exomes and Genomes Union Allele Count - Global | Integer | 1.0 | `#GN4_UNION_FLT >1` |  |
| FREQUENCY | GN4 HOM | #GN4_HOM_TOTAL | The gnomAD v4 Exomes and Genomes Homozygous Allele Count - Global | Integer | 1.0 | `#GN4_HOM_TOTAL >1` |  |
| FREQUENCY | GN4 HET | #GN4_HET_TOTAL | The gnomAD v4 Exomes and Genomes Heterozygous Allele Count - Global | Integer | 1.0 | `#GN4_HET_TOTAL >1` |  |
| FREQUENCY | GN4 HEMI | #GN4_HEMI_TOTAL | The gnomAD v4 Exomes and Genomes Hemizygous Allele Count - Global | Integer | 1.0 | `#GN4_HEMI_TOTAL >1` |  |
| FREQUENCY | GNE AF (%) | #GNE_FLT | The gnomAD Exomes (2.1) FILTER status | string | PASS | `#GNE_FLT=='PASS'` |  |
| FREQUENCY | GNE AF | #GNE_AF | The gnomAD Exomes (2.1) Allele Frequency - Global | float | .9 | `#GNE_AF>.9` |  |
| FREQUENCY | GNE AN ADJ | #GNE_AN_ADJ | The gnomAD Exomes (2.1) Allele Number - Global Adjusted | Integer | 1.0 | `#GNE_AN_ADJ>1` |  |
| FREQUENCY | GNE AC ADJ | #GNE_AC_ADJ | The gnomAD Exomes (2.1) Allele Count - Global Adjusted | Integer | 1.0 | `#GNE_AC_ADJ>1` |  |
| FREQUENCY | GNE AC HET | #GNE_AC_HET | The gnomAD Exomes (2.1) Heterozygous Allele Count - Global Adjusted | Integer | 1.0 | `#GNE_AC_HET >1` |  |
| FREQUENCY | GNE AC HOM | #GNE_AC_HOM | The gnomAD Exomes (2.1) Homozygous Allele Count - Global Adjusted | Integer | 1.0 | `#GNE_AC_HOM > 1` |  |
| FREQUENCY | GNE AC HEMI | #GNE_AC_HEMI | The gnomAD Exomes (2.1) Hemizygous Allele Count - Global Adjusted | Integer | 1.0 | `#GNE_AC_HEMI >1` |  |
| FREQUENCY | GNE AF (%) | #GNE_FLT | The gnomAD Exomes (2.1) FILTER status | string | PASS | `#GNE_FLT=='PASS'` |  |
| FREQUENCY | GNE AF | #GNE_AF | The gnomAD Exomes (2.1) Allele Frequency - Global | float | .9 | `#GNE_AF_AMR>.9` |  |
| FREQUENCY | GNE AN ADJ | #GNE_AN_ADJ | The gnomAD Exomes (2.1) Allele Number - Global Adjusted | Integer | 1.0 | `#GNE_AN_ADJ>1` |  |
| FREQUENCY | GNE AC ADJ | #GNE_AC_ADJ | The gnomAD Exomes (2.1) Allele Count - Global Adjusted | Integer | 1.0 | `#GNE_AC_ADJ>1` |  |
| FREQUENCY | GNE AC HET | #GNE_AC_HET | The gnomAD Exomes (2.1) Heterozygous Allele Count - Global Adjusted | Integer | 1.0 | `#GNE_AC_HET >1` |  |
| FREQUENCY | GNE AC HOM | #GNE_AC_HOM | The gnomAD Exomes (2.1) Homozygous Allele Count - Global Adjusted | Integer | 1.0 | `#GNE_AC_HOM > 1` |  |
| FREQUENCY | GNE AC HEMI | #GNE_AC_HEMI | The gnomAD Exomes (2.1) Hemizygous Allele Count - Global Adjusted | Integer | 1.0 | `#GNE_AC_HEMI >1` |  |
| FREQUENCY | GNE AMR AF | #GNE_AF_AMR | The gnomAD Exomes (2.1) Allele Frequency - Latino/Mixed American | float | .9 | `#GNE_AF_AMR>.9` |  |
| FREQUENCY | GNE AMR AN | #GNE_AN_AMR | The gnomAD Exomes (2.1) Allele Number - Latino/Mixed American | Integer | 1.0 | `#GNE_AN_AMR < 1` |  |
| FREQUENCY | GNE AMR AC | #GNE_AC_AMR | The gnomAD Exomes (2.1) Allele Count - Latino/Mixed American | Integer | 1.0 | `#GNE_AC_AMR <1` |  |
| FREQUENCY | GNE AMR HET | #GNE_HET_AMR | The gnomAD Exomes (2.1) Heterozygous Allele Count - Latino/Mixed American | Integer | 1.0 | `#GNE_HET_AMR < 1` |  |
| FREQUENCY | GNE AMR HOM | #GNE_HOM_AMR | The gnomAD Exomes (2.1) Homozygous Allele Count - Latino/Mixed American | Integer | 1.0 | `#GNE_HOM_AMR < 1` |  |
| FREQUENCY | GNE AMR HEMI | #GNE_HEMI_AMR | The gnomAD Exomes (2.1) Hemizygous Allele Count - Latino/Mixed American | Integer | 1.0 | `#GNE_HEMI_AMR <1` |  |
| FREQUENCY | GNE AFR AF | #GNE_AF_AFR | The gnomAD Exomes (2.1) Allele Frequency - African American | float | .11 | `#GNE_AF_AFR>.11` |  |
| FREQUENCY | GNE AFR AN | #GNE_AN_AFR | The gnomAD Exomes (2.1) Allele Number -African American | Integer | 1.0 | `#GNE_AN_AFR < 1` |  |
| FREQUENCY | GNE AFR AC | #GNE_AC_AFR | The gnomAD Exomes (2.1) Allele Count -African American | Integer | 1.0 | `#GNE_AC_AFR <1` |  |
| FREQUENCY | GNE AFR HET | #GNE_HET_AFR | The gnomAD Exomes (2.1) Heterozygous Allele Count - African American | Integer | 1.0 | `#GNE_HET_AFR < 1` |  |
| FREQUENCY | GNE AFR HOM | #GNE_HOM_AFR | The gnomAD Exomes (2.1) Homozygous Allele Count - African American | Integer | 1.0 | `#GNE_HOM_AFR < 1` |  |
| FREQUENCY | GNE AFR HEMI | #GNE_HEMI_AFR | The gnomAD Exomes (2.1) Hemizygous Allele Count - African American | Integer | 1.0 | `#GNE_HEMI_AFR <1` |  |
| FREQUENCY | GNE ASJ AF | #GNE_AF_ASJ | The gnomAD Exomes Ashkenazi Jewish allele frequency | float | .13 | `#GNE_AF_ASJ>.13` |  |
| FREQUENCY | GNE ASJ AN | #GNE_AN_ASJ | The gnomAD Exomes (2.1) Allele Number -Ashkenazi Jewish | Integer | 1.0 | `#GNE_AN_ASJ < 1` |  |
| FREQUENCY | GNE ASJ AC | #GNE_AC_ASJ | The gnomAD Exomes (2.1) Allele Count -Ashkenazi Jewish | Integer | 1.0 | `#GNE_AC_ASJ <1` |  |
| FREQUENCY | GNE ASJ HET | #GNE_HET_ASJ | The gnomAD Exomes (2.1) Heterozygous Allele Count - Ashkenazi Jewish | Integer | 1.0 | `#GNE_HET_ASJ < 1` |  |
| FREQUENCY | GNE ASJ HOM | #GNE_HOM_ASJ | The gnomAD Exomes (2.1) Homozygous Allele Count - Ashkenazi Jewish | Integer | 1.0 | `#GNE_HOM_ASJ < 1` |  |
| FREQUENCY | GNE ASJ HEMI | #GNE_HEMI_ASJ | The gnomAD Exomes (2.1) Hemizygous Allele Count - Ashkenazi Jewish | Integer | 1.0 | `#GNE_HEMI_ASJ <1` |  |
| FREQUENCY | GNE EAS | #GNE_AF_EAS | The gnomAD Exomes East Asian allele frequency | float | .15 | `#GNE_AF_EAS>.15` |  |
| FREQUENCY | GNE AN EAS | #GNE_AN_EAS | The gnomAD Exomes (2.1) Allele Number -East Asian | Integer | 1.0 | `#GNE_AN_EAS< 1` |  |
| FREQUENCY | GNE AC EAS | #GNE_AC_EAS | The gnomAD Exomes (2.1) Allele Count -East Asian | Integer | 1.0 | `#GNE_AC_EAS<1` |  |
| FREQUENCY | GNE HET EAS | #GNE_HET_EAS | The gnomAD Exomes (2.1) Heterozygous Allele Count - East Asian | Integer | 1.0 | `#GNE_HET_EAS < 1` |  |
| FREQUENCY | GNE HOM EAS | #GNE_HOM_EAS | The gnomAD Exomes (2.1) Homozygous Allele Count -East Asian | Integer | 1.0 | `#GNE_HOM_EAS < 1` |  |
| FREQUENCY | GNE HEMI EAS | #GNE_HEMI_EAS | The gnomAD Exomes (2.1) Hemizygous Allele Count - East Asian | Integer | 1.0 | `#GNE_HEMI_EAS <1` |  |
| FREQUENCY | GNE AF FIN | #GNE_AF_FIN | The gnomAD Exomes (2.1) European (Finnish) allele frequency | float | .17 | `#GNE_AF_FIN>.17` |  |
| FREQUENCY | GNE AN FIN | #GNE_AN_FIN | The gnomAD Exomes (2.1) Allele Number - European (Finnish) | Integer | 1.0 | `#GNE_AN_FIN< 1` |  |
| FREQUENCY | GNE AC FIN | #GNE_AC_FIN | The gnomAD Exomes (2.1) Allele Count - European (Finnish) | Integer | 1.0 | `#GNE_AC_FIN<1` |  |
| FREQUENCY | GNE HET FIN | #GNE_HET_FIN | The gnomAD Exomes (2.1) Heterozygous Allele Count - European (Finnish) | Integer | 1.0 | `#GNE_HET_FIN < 1` |  |
| FREQUENCY | GNE HOM FIN | #GNE_HOM_FIN | The gnomAD Exomes (2.1) Homozygous Allele Count - European (Finnish) | Integer | 1.0 | `#GNE_HOM_FIN < 1` |  |
| FREQUENCY | GNE HEMI FIN | #GNE_HEMI_FIN | The gnomAD Exomes (2.1) Hemizygous Allele Count - European (Finnish) | Integer | 1.0 | `#GNE_HEMI_FIN <1` |  |
| FREQUENCY | GNE AF NFE | #GNE_AF_NFE | The gnomAD Exomes (2.1) European (Non-Finnish) allele frequency | float | .19 | `#GNE_AF_NFE>.19` |  |
| FREQUENCY | GNE AN NFE | #GNE_AN_NFE | The gnomAD Exomes (2.1) Allele Number - European ((Non-Finnish)) | Integer | 1.0 | `#GNE_AN_NFE< 1` |  |
| FREQUENCY | GNE AC NFE | #GNE_AC_NFE | The gnomAD Exomes (2.1) Allele Count - European ((Non-Finnish)) | Integer | 1.0 | `#GNE_AC_NFE<1` |  |
| FREQUENCY | GNE HET NFE | #GNE_HET_NFE | The gnomAD Exomes (2.1) Heterozygous Allele Count - European ((Non-Finnish)) | Integer | 1.0 | `#GNE_HET_NFE < 1` |  |
| FREQUENCY | GNE HOM NFE | #GNE_HOM_NFE | The gnomAD Exomes (2.1) Homozygous Allele Count - European ((Non-Finnish)) | Integer | 1.0 | `#GNE_HOM_NFE < 1` |  |
| FREQUENCY | GNE HEMI NFE | #GNE_HEMI_NFE | The gnomAD Exomes (2.1) Hemizygous Allele Count - European ((Non-Finnish)) | Integer | 1.0 | `#GNE_HEMI_NFE <1` |  |
| FREQUENCY | GNE AF OTH | #GNE_AF_OTH | The gnomAD Exomes (2.1) European (Other) allele frequency | float | .21 | `#GNE_AF_OTH>.21` |  |
| FREQUENCY | GNE AN OTH | #GNE_AN_OTH | The gnomAD Exomes (2.1) Allele Number - European (Other) | Integer | 1.0 | `#GNE_AN_OTH< 1` |  |
| FREQUENCY | GNE AC OTH | #GNE_AC_OTH | The gnomAD Exomes (2.1) Allele Count - European (Other) | Integer | 1.0 | `#GNE_AC_OTH<1` |  |
| FREQUENCY | GNE HET OTH | #GNE_HET_OTH | The gnomAD Exomes (2.1) Heterozygous Allele Count - European (Other) | Integer | 1.0 | `#GNE_HET_OTH < 1` |  |
| FREQUENCY | GNE HOM OTH | #GNE_HOM_OTH | The gnomAD Exomes (2.1) Homozygous Allele Count - European (Other) | Integer | 1.0 | `#GNE_HOM_OTH < 1` |  |
| FREQUENCY | GNE HEMI OTH | #GNE_HEMI_OTH | The gnomAD Exomes (2.1) Hemizygous Allele Count - European ((Non-Finnish)) | Integer | 1.0 | `#GNE_HEMI_OTH <1` |  |
| FREQUENCY | GNE AF SAS | #GNE_AF_SAS | The gnomAD Exomes (2.1) South Asian allele frequency | float | .22 | `#GNE_AF_SAS>.22` |  |
| FREQUENCY | GNE AN SAS | #GNE_AN_SAS | The gnomAD Exomes (2.1) Allele Number - South Asian | Integer | 1.0 | `#GNE_AN_SAS< 1` |  |
| FREQUENCY | GNE AC SAS | #GNE_AC_SAS | The gnomAD Exomes (2.1) Allele Count - South Asian | Integer | 1.0 | `#GNE_AC_SAS<1` |  |
| FREQUENCY | GNE HET SAS | #GNE_HET_SAS | The gnomAD Exomes (2.1) Heterozygous Allele Count - South Asian | Integer | 1.0 | `#GNE_HET_SAS < 1` |  |
| FREQUENCY | GNE HOM SAS | #GNE_HOM_SAS | The gnomAD Exomes (2.1) Homozygous Allele Count - South Asian | Integer | 1.0 | `#GNE_HOM_SAS < 1` |  |
| FREQUENCY | GNE HEMI SAS | #GNE_HEMI_SAS | The gnomAD Exomes (2.1) Hemizygous Allele Count - South Asian | Integer | 1.0 | `#GNE_HEMI_SAS <1` |  |
| FREQUENCY | GNE AF CTRL | #GNE_AF_CTRL | The gnomAD Exomes (2.1) Control allele frequency | float | .22 | `#GNE_AF_CTRL>.22` |  |
| FREQUENCY | GNE AN CTRL | #GNE_AN_CTRL | The gnomAD Exomes (2.1) Allele Number - Control | Integer | 1.0 | `#GNE_AN_CTRL< 1` |  |
| FREQUENCY | GNE AC CTRL | #GNE_AC_CTRL | The gnomAD Exomes (2.1) Allele Count - Control | Integer | 1.0 | `#GNE_AC_CTRL<1` |  |
| FREQUENCY | GNE HET CTRL | #GNE_HET_CTRL | The gnomAD Exomes (2.1) Heterozygous Allele Count - Control | Integer | 1.0 | `#GNE_HET_CTRL < 1` |  |
| FREQUENCY | GNE HOM CTRL | #GNE_HOM_CTRL | The gnomAD Exomes (2.1) Homozygous Allele Count - Control | Integer | 1.0 | `#GNE_HOM_CTRL < 1` |  |
| FREQUENCY | GNE HEMI CTRL | #GNE_HEMI_CTRL | The gnomAD Exomes (2.1) Hemizygous Allele Count - Control | Integer | 1.0 | `#GNE_HEMI_CTRL <1` |  |
| FREQUENCY | GNG AF (%) | #GNG_FLT | The gnomAD Genomes (v3.1) FILTER status | string | PASS | `#GNG_FLT=='PASS'` |  |
| FREQUENCY | GNG AF | #GNG_AF | The gnomAD Genomes (v3.1) Allele Frequency - Global | float | .9 | `#GNG_AF_AMR>.9` |  |
| FREQUENCY | GNG AN ADJ | #GNG_AN_ADJ | The gnomAD Genomes (v3.1) Allele Number - Global Adjusted | Integer | 1.0 | `#GNG_AN_ADJ>1` |  |
| FREQUENCY | GNG AC ADJ | #GNG_AC_ADJ | The gnomAD Genomes (v3.1) Allele Count - Global Adjusted | Integer | 1.0 | `#GNG_AC_ADJ>1` |  |
| FREQUENCY | GNG AC HET | #GNG_AC_HET | The gnomAD Genomes (v3.1) Heterozygous Allele Count - Global Adjusted | Integer | 1.0 | `#GNG_AC_HET >1` |  |
| FREQUENCY | GNG AC HOM | #GNG_AC_HOM | The gnomAD Genomes (v3.1) Homozygous Allele Count - Global Adjusted | Integer | 1.0 | `#GNG_AC_HOM > 1` |  |
| FREQUENCY | GNG AC HEMI | #GNG_AC_HEMI | The gnomAD Genomes (v3.1) Hemizygous Allele Count - Global Adjusted | Integer | 1.0 | `#GNG_AC_HEMI >1` |  |
| FREQUENCY | GNG AMR AF | #GNG_AF_AMR | The gnomAD Genomes (v3.1) Allele Frequency - Latino/Mixed American | float | .9 | `#GNG_AF_AMR>.9` |  |
| FREQUENCY | GNG AMR AN | #GNG_AN_AMR | The gnomAD Genomes (v3.1) Allele Number - Latino/Mixed American | Integer | 1.0 | `#GNG_AN_AMR < 1` |  |
| FREQUENCY | GNG AMR AC | #GNG_AC_AMR | The gnomAD Genomes (v3.1) Allele Count - Latino/Mixed American | Integer | 1.0 | `#GNG_AC_AMR <1` |  |
| FREQUENCY | GNG AMR HET | #GNG_HET_AMR | The gnomAD Genomes (v3.1) Heterozygous Allele Count - Latino/Mixed American | Integer | 1.0 | `#GNG_HET_AMR < 1` |  |
| FREQUENCY | GNG AMR HOM | #GNG_HOM_AMR | The gnomAD Genomes (v3.1) Homozygous Allele Count - Latino/Mixed American | Integer | 1.0 | `#GNG_HOM_AMR < 1` |  |
| FREQUENCY | GNG AMR HEMI | #GNG_HEMI_AMR | The gnomAD Genomes (v3.1) Hemizygous Allele Count - Latino/Mixed American | Integer | 1.0 | `#GNG_HEMI_AMR <1` |  |
| FREQUENCY | GNG AFR AF | #GNG_AF_AFR | The gnomAD Genomes (v3.1) Allele Frequency - African American | float | .11 | `#GNG_AF_AFR>.11` |  |
| FREQUENCY | GNG AFR AN | #GNG_AN_AFR | The gnomAD Genomes (v3.1) Allele Number -African American | Integer | 1.0 | `#GNG_AN_AFR < 1` |  |
| FREQUENCY | GNG AFR AC | #GNG_AC_AFR | The gnomAD Genomes (v3.1) Allele Count -African American | Integer | 1.0 | `#GNG_AC_AFR <1` |  |
| FREQUENCY | GNG AFR HET | #GNG_HET_AFR | The gnomAD Genomes (v3.1) Heterozygous Allele Count - African American | Integer | 1.0 | `#GNG_HET_AFR < 1` |  |
| FREQUENCY | GNG AFR HOM | #GNG_HOM_AFR | The gnomAD Genomes (v3.1) Homozygous Allele Count - African American | Integer | 1.0 | `#GNG_HOM_AFR < 1` |  |
| FREQUENCY | GNG AFR HEMI | #GNG_HEMI_AFR | The gnomAD Genomes (v3.1) Hemizygous Allele Count - African American | Integer | 1.0 | `#GNG_HEMI_AFR <1` |  |
| FREQUENCY | GNG ASJ AF | #GNG_AF_ASJ | The gnomAD Genomes Ashkenazi Jewish allele frequency | float | .13 | `#GNG_AF_ASJ>.13` |  |
| FREQUENCY | GNG ASJ AN | #GNG_AN_ASJ | The gnomAD Genomes (v3.1) Allele Number -Ashkenazi Jewish | Integer | 1.0 | `#GNG_AN_ASJ < 1` |  |
| FREQUENCY | GNG ASJ AC | #GNG_AC_ASJ | The gnomAD Genomes (v3.1) Allele Count -Ashkenazi Jewish | Integer | 1.0 | `#GNG_AC_ASJ <1` |  |
| FREQUENCY | GNG ASJ HET | #GNG_HET_ASJ | The gnomAD Genomes (v3.1) Heterozygous Allele Count - Ashkenazi Jewish | Integer | 1.0 | `#GNG_HET_ASJ < 1` |  |
| FREQUENCY | GNG ASJ HOM | #GNG_HOM_ASJ | The gnomAD Genomes (v3.1) Homozygous Allele Count - Ashkenazi Jewish | Integer | 1.0 | `#GNG_HOM_ASJ < 1` |  |
| FREQUENCY | GNG ASJ HEMI | #GNG_HEMI_ASJ | The gnomAD Genomes (v3.1) Hemizygous Allele Count - Ashkenazi Jewish | Integer | 1.0 | `#GNG_HEMI_ASJ <1` |  |
| FREQUENCY | GNG EAS | #GNG_AF_EAS | The gnomAD Genomes East Asian allele frequency | float | .15 | `#GNG_AF_EAS>.15` |  |
| FREQUENCY | GNG AN EAS | #GNG_AN_EAS | The gnomAD Genomes (v3.1) Allele Number -East Asian | Integer | 1.0 | `#GNG_AN_EAS< 1` |  |
| FREQUENCY | GNG AC EAS | #GNG_AC_EAS | The gnomAD Genomes (v3.1) Allele Count -East Asian | Integer | 1.0 | `#GNG_AC_EAS<1` |  |
| FREQUENCY | GNG HET EAS | #GNG_HET_EAS | The gnomAD Genomes (v3.1) Heterozygous Allele Count - East Asian | Integer | 1.0 | `#GNG_HET_EAS < 1` |  |
| FREQUENCY | GNG HOM EAS | #GNG_HOM_EAS | The gnomAD Genomes (v3.1) Homozygous Allele Count -East Asian | Integer | 1.0 | `#GNG_HOM_EAS < 1` |  |
| FREQUENCY | GNG HEMI EAS | #GNG_HEMI_EAS | The gnomAD Genomes (v3.1) Hemizygous Allele Count - East Asian | Integer | 1.0 | `#GNG_HEMI_EAS <1` |  |
| FREQUENCY | GNG AF FIN | #GNG_AF_FIN | The gnomAD Genomes (v3.1) European (Finnish) allele frequency | float | .17 | `#GNG_AF_FIN>.17` |  |
| FREQUENCY | GNG AN FIN | #GNG_AN_FIN | The gnomAD Genomes (v3.1) Allele Number - European (Finnish) | Integer | 1.0 | `#GNG_AN_FIN< 1` |  |
| FREQUENCY | GNG AC FIN | #GNG_AC_FIN | The gnomAD Genomes (v3.1) Allele Count - European (Finnish) | Integer | 1.0 | `#GNG_AC_FIN<1` |  |
| FREQUENCY | GNG HET FIN | #GNG_HET_FIN | The gnomAD Genomes (v3.1) Heterozygous Allele Count - European (Finnish) | Integer | 1.0 | `#GNG_HET_FIN < 1` |  |
| FREQUENCY | GNG HOM FIN | #GNG_HOM_FIN | The gnomAD Genomes (v3.1) Homozygous Allele Count - European (Finnish) | Integer | 1.0 | `#GNG_HOM_FIN < 1` |  |
| FREQUENCY | GNG HEMI FIN | #GNG_HEMI_FIN | The gnomAD Genomes (v3.1) Hemizygous Allele Count - European (Finnish) | Integer | 1.0 | `#GNG_HEMI_FIN <1` |  |
| FREQUENCY | GNG AF NFE | #GNG_AF_NFE | The gnomAD Genomes (v3.1) European (Non-Finnish) allele frequency | float | .19 | `#GNG_AF_NFE>.19` |  |
| FREQUENCY | GNG AN NFE | #GNG_AN_NFE | The gnomAD Genomes (v3.1) Allele Number - European ((Non-Finnish)) | Integer | 1.0 | `#GNG_AN_NFE< 1` |  |
| FREQUENCY | GNG AC NFE | #GNG_AC_NFE | The gnomAD Genomes (v3.1) Allele Count - European ((Non-Finnish)) | Integer | 1.0 | `#GNG_AC_NFE<1` |  |
| FREQUENCY | GNG HET NFE | #GNG_HET_NFE | The gnomAD Genomes (v3.1) Heterozygous Allele Count - European ((Non-Finnish)) | Integer | 1.0 | `#GNG_HET_NFE < 1` |  |
| FREQUENCY | GNG HOM NFE | #GNG_HOM_NFE | The gnomAD Genomes (v3.1) Homozygous Allele Count - European ((Non-Finnish)) | Integer | 1.0 | `#GNG_HOM_NFE < 1` |  |
| FREQUENCY | GNG HEMI NFE | #GNG_HEMI_NFE | The gnomAD Genomes (v3.1) Hemizygous Allele Count - European ((Non-Finnish)) | Integer | 1.0 | `#GNG_HEMI_NFE <1` |  |
| FREQUENCY | GNG AF OTH | #GNG_AF_OTH | The gnomAD Genomes (v3.1) European (Other) allele frequency | float | .21 | `#GNG_AF_OTH>.21` |  |
| FREQUENCY | GNG AN OTH | #GNG_AN_OTH | The gnomAD Genomes (v3.1) Allele Number - European (Other) | Integer | 1.0 | `#GNG_AN_OTH< 1` |  |
| FREQUENCY | GNG AC OTH | #GNG_AC_OTH | The gnomAD Genomes (v3.1) Allele Count - European (Other) | Integer | 1.0 | `#GNG_AC_OTH<1` |  |
| FREQUENCY | GNG HET OTH | #GNG_HET_OTH | The gnomAD Genomes (v3.1) Heterozygous Allele Count - European (Other) | Integer | 1.0 | `#GNG_HET_OTH < 1` |  |
| FREQUENCY | GNG HOM OTH | #GNG_HOM_OTH | The gnomAD Genomes (v3.1) Homozygous Allele Count - European (Other) | Integer | 1.0 | `#GNG_HOM_OTH < 1` |  |
| FREQUENCY | GNG HEMI OTH | #GNG_HEMI_OTH | The gnomAD Genomes (v3.1) Hemizygous Allele Count - European ((Non-Finnish)) | Integer | 1.0 | `#GNG_HEMI_OTH <1` |  |
| FREQUENCY | GNG AF SAS | #GNG_AF_SAS | The gnomAD Genomes (v3.1) South Asian allele frequency | float | .22 | `#GNG_AF_SAS>.22` |  |
| FREQUENCY | GNG AN SAS | #GNG_AN_SAS | The gnomAD Genomes (v3.1) Allele Number - South Asian | Integer | 1.0 | `#GNG_AN_SAS< 1` |  |
| FREQUENCY | GNG AC SAS | #GNG_AC_SAS | The gnomAD Genomes (v3.1) Allele Count - South Asian | Integer | 1.0 | `#GNG_AC_SAS<1` |  |
| FREQUENCY | GNG HET SAS | #GNG_HET_SAS | The gnomAD Genomes (v3.1) Heterozygous Allele Count - South Asian | Integer | 1.0 | `#GNG_HET_SAS < 1` |  |
| FREQUENCY | GNG HOM SAS | #GNG_HOM_SAS | The gnomAD Genomes (v3.1) Homozygous Allele Count - South Asian | Integer | 1.0 | `#GNG_HOM_SAS < 1` |  |
| FREQUENCY | GNG HEMI SAS | #GNG_HEMI_SAS | The gnomAD Genomes (v3.1) Hemizygous Allele Count - South Asian | Integer | 1.0 | `#GNG_HEMI_SAS <1` |  |
| FREQUENCY | GNG AF CTRL | #GNG_AF_CTRL | The gnomAD Genomes (v3.1) Control allele frequency | float | .22 | `#GNG_AF_CTRL>.22` |  |
| FREQUENCY | GNG AN CTRL | #GNG_AN_CTRL | The gnomAD Genomes (v3.1) Allele Number - Control | Integer | 1.0 | `#GNG_AN_CTRL< 1` |  |
| FREQUENCY | GNG AC CTRL | #GNG_AC_CTRL | The gnomAD Genomes (v3.1) Allele Count - Control | Integer | 1.0 | `#GNG_AC_CTRL<1` |  |
| FREQUENCY | GNG HET CTRL | #GNG_HET_CTRL | The gnomAD Genomes (v3.1) Heterozygous Allele Count - Control | Integer | 1.0 | `#GNG_HET_CTRL < 1` |  |
| FREQUENCY | GNG HOM CTRL | #GNG_HOM_CTRL | The gnomAD Genomes (v3.1) Homozygous Allele Count - Control | Integer | 1.0 | `#GNG_HOM_CTRL < 1` |  |
| FREQUENCY | GNG HEMI CTRL | #GNG_HEMI_CTRL | The gnomAD Genomes (v3.1) Hemizygous Allele Count - Control | Integer | 1.0 | `#GNG_HEMI_CTRL <1` |  |
| FREQUENCY | 1K GENOME AF (%) | #1000GP1_AF | The allele frequency of the variant in 1000 GenomeÂ | float | .2 | `#1000GP1_AF>.2` |  |
| FREQUENCY | ESP AFRICAN AF (%) | #ESP6500_AA_AF | The allele frequency of the variant in Exome Seq Project - African Americans population | float | .3 | `#ESP6500_AA_AF>.3` |  |
| FREQUENCY | ESP EUROPEAN AF (%) | #ESP6500_EA_AF | The allele frequency of the variant in Exome Seq Project - European population | float | .4 | `#ESP6500_EA_AF>.4` |  |
| FREQUENCY | DBSNP AF (%) | #DBGMAF | The minor allele frequency of the variant in dbSNP | float | .5 | `#DBGMAF>.5` |  |
| FREQUENCY | HAN AF (%) | #CVR_AF | The allele frequency of the variant in CONVERGE project for Han Chinese population | float | .6 | `#CVR_AF>60` |  |
| FREQUENCY | GNOMAD FLAG | #GNOMAD_FLAG | "AC0 indicates that the variant has an allele count of zero in the gnomAD dataset, meaning it was not observed in any samples, which suggests the variant may be extremely rare or private to a specific population. AS_VQSR refers to Allele-Specific Variant Quality Score Recalibration, a quality control process that recalibrates variant quality scores using known high-confidence variants and indicates the variant has passed this filtering step. InbreedingCoeff represents the inbreeding coefficient of the individuals from whom the variant was called, where higher values indicate greater inbreeding and a higher risk of homozygosity for recessive alleles, potentially influencing variant interpretation. PASS indicates that the variant has passed all quality control filters and is considered high-quality for inclusion in the dataset. RF stands for Random Forest, a machine learning-based variant quality filtering method, and indicates that the variant has passed a classification model based on features such as sequence context, depth, and quality and is considered reliable." | #GNOMAD_FLAG=='AC0' |  |  |  |
| FREQUENCY | #COLOR_AF | #COLOR_AF | This filter shows the number of homozygous variants found within the COLORSDB database, helping to evaluate variant distribution in homozygous states. | Integer | 5.0 | `#COLOR_AF<5` |  |
| FREQUENCY | #COLOR_HOM | #COLOR_HOM | This filter shows the number of homozygous variants found within the COLORSDB database, helping to evaluate variant distribution in homozygous states. | Integer | 5.0 | `#COLOR_HOM<5` |  |
| FREQUENCY | #COLOR_HET | #COLOR_HET | The filter counts heterozygous variants in the COLORSDB database, which can be useful for assessing the distribution of heterozygous mutations in the dataset. | Integer | 5.0 | `#COLOR_HET<5` |  |
| FREQUENCY | #COLOR_HEMI | #COLOR_HEMI | This filter displays the number of hemizygous variants found in the COLORSDB dataset, useful for analyzing the hemizygous state of variants. | Integer | 5.0 | `#COLOR_HEMI<5` |  |
| Mitochondria | MitoMap AF (%) | #MM_AF | The allele frequency of the variant in MitoMap | Float | .2 | `#MM_AF>.2` |  |
| CNV/SV | LEN | #SV_LEN | The CNV/SV length | Integer | 123 | `#SV_LEN>123` |  |
| CNV/SV | %RMSK | #SV_RMSK_PERCENT | The percentage of bases overlapping genomic repeats | Float (0-100) | 10 | `#SV_RMSK_PERCENT<70` |  |
| CNV/SV | M.EXONS | #SV_EXONS | Maximum nuber of exons affected within genes by this CNV | Integer | 10 | `#SV_EXONS>10` |  |
| CNV/SV | ENHS | #SV_ENHANCERS | Number of enhancers affected by this CNV | Integer | 10 | `#SV_ENHANCERS>1` |  |
| CNV/SV | GENES | #SV_GENES | Number of genes affected by this CNV | Integer | 10 | `#SV_GENES>1` |  |
| CNV/SV | MAX AF | #MAX_AF | Maximum allele frequency for events in reference populations | Integer (<100) | 10 | `#MAX_AF<10` | `*Works on CNVs and SNVs` |
| CNV/SV | EFFECT | #SV_EFFECT | Structural Variant Effect | String | ROH, DEL, DUP, BND, INV, INS, REP | `#SV_EFFECT=='DEL'` |  |
| CNV/SV | ASSOCIATED SAMPLES | #FATHER_GT | Zygosity of event in Father | String | HET, HOM, REF | `#FATHER_GT=='HET'` | `*Works on CNVs and SNVs` |
| CNV/SV |  | #MOTHER_GT | Zygosity of event in Mother | String | HET, HOM, REF | `#MOTHER_GT=='HET'` | `*Works on CNVs and SNVs` |
| CNV/SV | IN-HOUSE LOCAL VARIANT | #SV_LV | Counts of event with 80% overlap in other samples | Integer |  | `#SV_LV<10` |  |
| CNV/SV | ALT PERCENT | #ALT_PERCENT | Allele frequency of the event based on read depth | Integer |  | `#ALT_PERCENT>50` |  |
| CNV/SV | ClinVar | #CV_CLINSIG | ClinVar Classification | String | 'Pathogenic', 'Likely Pathogenic', 'Variant of Unknown Significance', 'Likely Benign', 'Benign' | `#CV_CLINSIG=='Pathogenic'` | `*Works on CNVs and SNVs` |
| CNV/SV | CLIN_GEN_HAPLO | #CLIN_GEN_HAPLO | A gene is considered to exhibit haploinsufficiency if a single functional copy of the gene does not provide enough of the gene product, leading to a disease or clinical phenotype. ClinGen assigns a haploinsufficiency score to indicate the level of evidence supporting this condition. Scores range from 0 (no evidence) to 3 (strong evidence), and they are supported by clinical case reports, literature, and research showing that a loss-of-function mutation or deletion leads to a clinical syndrome. | #CLIN_GEN_HAPLO===0 |  |  |  |
| CNV/SV | CLIN_GEN_TRIPLO | #CLIN_GEN_TRIPLO | Triplosensitivity refers to a gene's behavior when there are three copies of the gene (e.g., due to duplication). This can cause overexpression of the gene product, leading to a clinical phenotype or disease. Similar to haploinsufficiency, ClinGen assigns a triplosensitivity score to indicate how well-supported the evidence is for the condition related to an extra copy of the gene. Scores range from 0 (no evidence) to 3 (strong evidence). | Integer | 1: NoEvidenceAvailable 2: LittleEvidence 3: SomeEvidence 4: SufficientEvidence 40: DosageSensitivityUnlikely | `#CLIN_GEN_TRIPLO===40` |  |
| CNV/SV | Cytogenic Region | #SV_CYTO_REGIONS | The cytogenetic region nomenclature is a system used to describe specific locations on chromosomes, based on their banding patterns. This system helps geneticists and clinicians identify chromosomal regions that may be implicated in diseases or other genetic conditions. | Array |  | `#SV_CYTO_REGIONS.includes('p12.2')` |  |
| CNV/SV | Copy Number | #SV_COPY_NUMBER | Number of copies of the CNV or SV | Integer |  | `#SV_COPY_NUMBER > 20` |  |
| CNV/SV | Repeat | #SV_REPEAT_CAT | Category of repeat expansion | String | Unknown', 'Mutation', 'PreMutation', 'WildType' | `#SV_REPEAT_CAT==='Unknown'` |  |
| CNV/SV | Repeat | #SV_REPEAT_VAL | Number of copies of the given repeat | Integer |  | `#SV_REPEAT_VAL > 17` |  |
| CNV/SV | Repeat | #SV_REPEAT_UNIT | The repeat unit in nucleotide representation | String |  | `#SV_REPEAT_UNIT && #SV_REPEAT_UNIT.includes('TT')` |  |
| CNV/SV |  | #SNV_DEL_VARS | Overlapping SNVs within the CNV/SV | Integer |  | `#SNV_DEL_VARS>1` |  |
| CNV/SV |  | #SNV_VARS | Overlapping SNVs within the CNV/SV predicted to be deleterious based on ACMG classification (VUS, LP, P) and Max AF less than disease frequency. | Integer |  | `#SNV_VARS>1` |  |
| CNV/SV | OMIM Genes | #SV_OMIM_GENE_ABBR | Inheritance Pattern OMIM | String | AR, AD, XL | `#SV_OMIM_GENE_ABBR.includes('AR')` |  |
| CNV/SV | CNV/SV Pheno | #SV_MAX_PHENO_SCORE | Phenotypic score for CNV/SV | Float | 1 | `#SV_MAX_PHENO_SCORE` |  |
| CNV/SV | CHR_START | #SV_CHR_START | CNV/SV Chromosome Start | Float | 1 | `#SV_CHR_START==1` |  |
| CNV/SV | CHR_END | #SV_CHR_END | CNV/SV Chromosome End | Float | 1 | `#SV_CHR_END==1` |  |
| CNV/SV | SV_POS_START | #SV_POS_START | CNV/SV Chromosome Position Start | Float | 1435818 | `#SV_POS_START==1435818` |  |
| CNV/SV | SV_POS_END | #SV_POS_END | CNV/SV Chromosome Position End | Float | 1535818 | `#SV_POS_END==1535818` |  |
| CNV/SV |  | #ACMG.includes | ACMG includes will capture all values that are associated with the value. *DOES NOT WORK ON FAST TRACK | String | 'Pathogenic', 'Likely Pathogenic', 'Variant of Unknown Significance', 'Likely Benign', 'Benign' | `#ACMG.includes('Pathogenic')` | `*Will capture Likely Pathogenic as well` |
| CNV/SV |  | #ACMGLEVEL | The ACMG class level in number, *SHOULD NOT BE USED ON FASTTRACK | integer | "Benign': 1,'Likely benign': 2,'Uncertain significance': 3,'Likely pathogenic': 4,'Pathogenic': 5" | `#ACMGLEVEL==1` |  |
| CNV/SV Evidence | PR | #PR | Total paired-end read support (PR_REF + PR_ALT) | Integer | 19 | `#PR > 10` |  |
| CNV/SV Evidence | PR_REF | #PR_REF | Paired-end reads supporting the reference allele | Integer | 16 | `#PR_REF > 10` |  |
| CNV/SV Evidence | PR_ALT | #PR_ALT | Paired-end reads supporting the variant (alternate allele) | Integer | 3 | `#PR_ALT > 2` |  |
| CNV/SV Evidence | SR | #SR | Total split-read support (SR_REF + SR_ALT) | Integer | 12 | `#SR > 5` |  |
| CNV/SV Evidence | SR_REF | #SR_REF | Split reads supporting the reference allele | Integer | 10 | `#SR_REF > 5` |  |
| CNV/SV Evidence | SR_ALT | #SR_ALT | Split reads supporting the variant breakpoint | Integer | 2 | `#SR_ALT > 1` |  |
| CNV/SV Evidence | DR | #DR | Read depth supporting the reference allele | Integer | 25 | `#DR > 20` |  |
| CNV/SV Evidence | DV | #DV | Read depth supporting the variant allele | Integer | 8 | `#DV > 5` |  |
| CNV/SV Evidence | COVERAGE | #COVERAGE | Total read depth at the locus | Integer | 33 | `#COVERAGE > 30` |  |
| CNV/SV Evidence | AD | #AD | Total allelic depth (AD_REF + AD_ALT) | Integer | 33 | `#AD > 30` |  |
| CNV/SV Evidence | AD_REF | #AD_REF | Allelic depth supporting the reference allele | Integer | 25 | `#AD_REF > 20` |  |
| CNV/SV Evidence | AD_ALT | #AD_ALT | Allelic depth supporting the alternate allele | Integer | 8 | `#AD_ALT > 5` |  |
| CNV/SV Evidence | REFPAIR | #REFPAIR | Read pairs supporting the reference allele (often equivalent to PR_REF depending on caller) | Integer | 16 | `#REFPAIR > 10` |  |
| CNV/SV Evidence | RP | #RP | Total read pair support at the locus (may overlap with PR depending on caller) | Integer | 19 | `#RP > 10` |  |
| CNV/SV Evidence | PR_ALTPCT | #PR_ALTPCT | Percentage of paired reads supporting the variant: (PR_ALT / (PR_REF + PR_ALT)) * 100 | Float | 15.8 | `#PR_ALTPCT > 10` |  |
| CNV/SV Evidence | SR_ALTPCT | #SR_ALTPCT | Percentage of split reads supporting the variant: (SR_ALT / (SR_REF + SR_ALT)) * 100 | Float | 16.7 | `#SR_ALTPCT > 10` |  |
| CNV/SV Evidence | PR_SR_ALTPCT | #PR_SR_ALTPCT | Combined variant support percentage: (PR_ALT + SR_ALT) / (PR_REF + PR_ALT + SR_REF + SR_ALT) * 100 | Float | 15.5 | `#PR_SR_ALTPCT > 10` |  |
