# Database Schema

## Overview

PETadex SQL database is an ordered and accessible way to access the petadex project data via pgadmin4 or your favourite PostgreSQL program.

This documentation is automatically generated from the live database schema.

---

Auto-generated on Tue Mar 24 19:47:49 UTC 2026


## Tables

### AA_SEQ_FEATURES Table

**Description:** Contains per-residue physicochemical feature profiles for protein sequences. Each feature (mass, pi, hpath, pka, pkb, inter, octan) is stored as an array with one value per amino acid position, enabling protein characterization and machine learning analysis.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | text | No |  |  |
 | sequence | text | No |  |  |
 | sequence_length | integer | Yes |  |  |
 | created_at | timestamp without time zone | Yes | now() |  |
 | mass | ARRAY | Yes |  |  |
 | pi | ARRAY | Yes |  |  |
 | inter | ARRAY | Yes |  |  |
 | octan | ARRAY | Yes |  |  |
 | hpath | ARRAY | Yes |  |  |
 | pka | ARRAY | Yes |  |  |
 | pkb | ARRAY | Yes |  |  |


### BLAST_NR_METADATA Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | genbank_accession_id | character varying | No |  |  |
 | organism | text | Yes |  |  |
 | taxonomy_id | integer | Yes |  |  |
 | protein_name | text | Yes |  |  |
 | gene_names | ARRAY | Yes |  |  |
 | subcellular_location | text | Yes |  |  |
 | signal_peptide | text | Yes |  |  |
 | protein_length | integer | Yes |  |  |
 | function_description | text | Yes |  |  |
 | lineage | ARRAY | Yes |  |  |
 | kingdom | text | Yes |  |  |
 | phylum | text | Yes |  |  |
 | class | text | Yes |  |  |
 | order_name | text | Yes |  |  |
 | family_taxonomy | text | Yes |  |  |
 | genus | text | Yes |  |  |
 | species | text | Yes |  |  |
 | strain | text | Yes |  |  |
 | isolation_source | text | Yes |  |  |
 | host | text | Yes |  |  |
 | date_entered | timestamp without time zone | Yes | now() |  |


### CHROMATOGRAPHY_DATA Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | chromatogram_id | character varying(7) | No |  | Accession that refers to the chromatogram / chromatography run. Has two letters that refers to the assay name and 5 letters that refers to the individual chromatograph in the assay.+
 ex. HC00001 for the first run of the Halo Chromatography assay |
 | retention_time_minutes | ARRAY | Yes |  | The outputted retention time in minutes. |
 | relative_intensity | ARRAY | Yes |  | The outputted relative intensity for each given retention timepoint. |
 | gene_id | text | Yes |  | The gene of the protein that is being expressed. Refers to "gene_metadata" |
 | plasmid_id | text | Yes |  | Refers to the plasmid the gene was cloned into |
 | experimental_condition_id | text | Yes |  | The conditions that the reaction took place in.                                                                                                                                           +
 Refers to 'experimental_conditions' |
 | methods | text | Yes |  | Refers to 'experimental_methods' |
 | exp_id | character varying | Yes |  | Refers to 'experiment_metadata' |
 | operator | text | Yes |  | Who was in charge of the plate |
 | date_created | timestamp with time zone | Yes |  | When the reaction started |
 | date_read | timestamp with time zone | Yes |  | When the sample was measured. |
 | date_entered | timestamp with time zone | Yes | now() | Auto |


### CHROMATOGRAPHY_PEAKS Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | chromatograph_id | character varying(7) | No |  |  |
 | product_identity | text | No |  |  |
 | product_release_molar | real | Yes |  |  |
 | product_molecular_weight | real | Yes |  |  |
 | date_entered | timestamp with time zone | Yes | now() |  |


### DOCKING_ANALYSIS Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | docking_job_id | character varying(12) | No |  | primary.key + foreign.key+
                                                                             +
 Refers to 'docking_data'. |
 | conformation | real | No |  | primary.key                                 +
                                                                             +
 The number of the conformation within the outputted docking pdbqt. |
 | spatial_properties | ARRAY | Yes |  |  |
 | binding_energy | real | Yes |  |  |
 | properties_script | text | Yes |  |  |
 | date_entered | timestamp with time zone | Yes | now() |  |


### DOCKING_DATA Table

**Description:** The table will contain the predicted conformation and gibbs free energy of binding for each run within a job.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | docking_job_id | character varying | No |  | Accession for the docking conformation | letters refer to the software used, first set of numbers is the batch of conformations, second set of numbers refers to the conformation within the job |
 | docking_batch_id | character varying | Yes |  | Accession of the docking job | refers to docking_metadata |
 | date_entered | timestamp with time zone | Yes | now() | now() |
 | pdb_id | character varying | Yes |  | The structure used as the receptor | refers to pdb_accessions |
 | ligand_id | character varying | Yes |  | The ligand used for docking | refers to ligands |


### DOCKING_METADATA Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | docking_batch_id | character varying | No |  | Unique docking job identifier with 2 letters (refers to the assay name) and 5 numbers (refers to order of plate creation) ex. LS00001 |
 | prepare_receptor | character varying | Yes |  | The structure used as the receptor | refers to pdb_accessions |
 | prepare_ligand | character varying | Yes |  | The ligand used for docking | refers to ligands |
 | gridbox_center | ARRAY | Yes |  | [x, y, z] of the gridbox used as the area for docking |
 | gridbox_size | ARRAY | Yes |  | [x, y, z] of the size of the gridbox |
 | rigid_receptor | boolean | Yes |  | Boolean if the receptor is rigid or includes flexible residues |
 | software | character varying | Yes |  | The software used to calculate the docking |
 | algorithm | character varying | Yes |  | Algorithm used to perform the docking |
 | exhaustiveness | integer | Yes |  |  |
 | procedure_script | character varying | Yes |  |  |
 | date_entered | timestamp with time zone | No | now() |  |
 | date_ran | timestamp with time zone | Yes |  |  |
 | experiment_id | character varying | Yes |  |  |
 | exp_description | character varying | Yes |  |  |


### ENZYME_FASTAA Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | enzyme_id | integer | No |  | primary.key                                                                                                                                                                                                                                +
                                                                                                                                                                                                                                                                            +
 Enzymes are the PETadex sequences amino acid sequences clustered to 90%. The sequences that compose an 'enzyme' cluster are called 'variants'. The 'variant' that is the 90% clustering centroid is the 'enzyme' representative and is given a unique numeric identifier. |
 | contig_id | integer | Yes |  | foreign.key                                                                                                                                                                                                                               +
                                                                                                                                                                                                                                                                            +
 The assembled contig from Logan that contains the open reading frame. |
 | orf_start | integer | Yes |  | The start nucleotide of the open reading frame. If the ORF is partial, where the start codon is missing, then the orf_start is 0. |
 | orf_end | integer | Yes |  | The end nucleotide of the open reading frame. If the ORF is partial, where the stop codon is missing, then the orf_end is -1. |
 | translated_sequence | text | Yes |  | The nucleotide sequence of the open reading frame translated into amino acids. |
 | genbank_accession_id | character varying(16) | Yes |  | foreign.key                                                                                                                                                                                                      +
                                                                                                                                                                                                                                                                            +
 The genbank protein accession from PETadex NR. |
 | orf_type | smallint | Yes |  | Describes the completeness of the ORF.                                                                                                                                                                                                    +
 0 = complete + positive sense                                                                                                                                                                                                                                              +
 1 = 5' partial + positive sense                                                                                                                                                                                                                                            +
 2 = 3' partial + positive sense                                                                                                                                                                                                                                            +
 3 = 5' and 3' partial + positive sense                                                                                                                                                                                                                                     +
 4 = complete + negative sense                                                                                                                                                                                                                                              +
 5 = 5' partial + negative sense                                                                                                                                                                                                                                            +
 6 = 3' partial + negative sense                                                                                                                                                                                                                                            +
 7 = 5' and 3' partial + negative sense |
 | library_id | character varying | Yes |  | foreign.key                                                                                                                                                                                                                    +
                                                                                                                                                                                                                                                                            +
 The SRA library that contains the assembled contig from Logan. |


### ENZYME_TAXONOMY Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | enzyme_id | integer | No |  | primary.key                                                                                                                                                                                                                                +
                                                                                                                                                                                                                                                                            +
 Enzymes are the PETadex sequences amino acid sequences clustered to 90%. The sequences that compose an 'enzyme' cluster are called 'variants'. The 'variant' that is the 90% clustering centroid is the 'enzyme' representative and is given a unique numeric identifier. |
 | family | integer | Yes |  | Families are the 'enzyme' amino acid sequences clustered to 30%. The 'enzyme' that is the 90% clustering centroid is the 'family' representative and is given a unique numeric identifier. |
 | family_pid | numeric | Yes |  | The amino acid full length percentage identity to the 'family' representative. The 'family' representative has a percentage identity of 100.0%. |
 | component | smallint | Yes |  |  |


### EXPERIMENT_METADATA Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | exp_id | character varying | No |  |  |
 | exp_name | text | Yes |  |  |
 | description | text | Yes |  |  |
 | objective | text | Yes |  |  |
 | reference | text | Yes |  |  |
 | date_entered | timestamp with time zone | Yes | now() |  |


### EXPERIMENTAL_CONDITIONS Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | experimental_condition_id | character varying(8) | No |  | primary.key                                                                     +
 The conditions that dictate the activity of a given construct within an experiment.                                                          +
 ex. CND00001 |
 | substrates | ARRAY | Yes |  | foreign.key for substrate_metadata                                                                           +
 A list of the substrates present within the experimental conditions.                                                                         +
 ex. {bhet,mhet} |
 | substrate_molarities | ARRAY | Yes |  | A list of the molar concentrations of the substrates with the same order as the column 'substrates'+
 ex. {0.0125, 0.0025} |
 | inhibitors | ARRAY | Yes |  | foreign.key for inhibitor_metadata                                                                           +
 A list of the inhibitors present within the experimental conditions.                                                                         +
 ex. {benzamidine, chlorogenic_acid} |
 | inhibitor_molaries | ARRAY | Yes |  | A list of the molar concentrations of the inhibitors with the same order as the column 'inhibitors'  +
 ex. {0.0125, 0.0025} |
 | ph | real | Yes |  |  |
 | temp_celsius | real | Yes |  |  |
 | is_purified_protein | boolean | Yes |  |  |
 | organism | text | Yes |  |  |
 | date_entered | timestamp with time zone | Yes | now() |  |


### FAMILY_UMAP_COORDINATES Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | family_id | integer | No |  |  |
 | umap_x | double precision | No |  |  |
 | umap_y | double precision | No |  |  |
 | family_size | integer | No |  |  |


### FASTAA Table

**Description:** Primary table for storing biological amino acid sequence data of wildtype and mutant enzymes.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | character varying | No |  | Unique sequence identifier |
 | aa_sequence | character varying | Yes |  | Full ORF amino acid sequence |
 | source | character varying | Yes |  | Database containing the accession or method of synthesis |
 | date_entered | timestamp with time zone | Yes | now() | Auto |
 | genotype | character varying | Yes |  | HGVS nomenclature describing changes applied to the sequence |
 | genotype_description | character varying | Yes |  | Brief description of the genotype / modifications applied to the sequence |
 | synthetic | boolean | Yes |  | Is the sequence found within nature or synthetic |
 | parent_accessions | ARRAY | Yes |  | The accessions used to synthesize the sequence |
 | parent_genes | ARRAY | Yes |  | The genes used to synthesize the accession  |
 | synonyms | ARRAY | Yes |  | Common names of the enzyme |
 | in_gene_metadata | boolean | Yes |  |  |


### GENE_METADATA Table

**Description:** This table contains all of the metadata that is tied to a synthesized gene.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | gene | character varying | No |  | Unique gene identifier that is the common name of the gene or accession consisting of 2 letters (refers to the accession source) and 5 numbers (refers to order of synthesis) ex. LG00001 |
 | nickname | character varying | Yes |  | A common name for the gene that is randomly generated in the format of: adjective + noun. Automatically filled from nicknames_list. ex. DaffyDuck |
 | accession | character varying | Yes |  | The accession for the amino acid sequence of the gene |
 | orf_nt_sequence | character varying | Yes |  | The ORF nucleotide sequence |
 | left_homology_arm | character varying | Yes |  | The left homology arm used to insert the gene into the plasmid. |
 | right_homology_arm | character varying | Yes |  | The right homology arm used to insert the gene into the plasmid. |
 | batch | character varying | Yes |  | An identifier to the batch that the gene was ordered in. |
 | date_entered | timestamp with time zone | Yes | now() | Auto |
 | genetic_code | character varying | Yes |  | The organism that the gene was optimized for |


### INTERPRO_SCAN_RESULTS Table

**Description:** Stores relevant domains for the corresponding protein.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | id | integer | No | nextval('interpro_scan_results_id_seq'::regclass) |  |
 | protein_id | character varying(255) | No |  |  |
 | sequence_md5 | character varying(32) | Yes |  |  |
 | sequence_length | integer | Yes |  |  |
 | library_name | character varying(100) | No |  |  |
 | signature_accession | character varying(100) | Yes |  |  |
 | signature_name | character varying(255) | Yes |  |  |
 | signature_description | text | Yes |  |  |
 | match_start | integer | Yes |  |  |
 | match_end | integer | Yes |  |  |
 | evalue | double precision | Yes |  |  |
 | score | double precision | Yes |  |  |
 | is_representative | boolean | Yes | false |  |
 | interpro_accession | character varying(50) | Yes |  |  |
 | interpro_name | character varying(255) | Yes |  |  |
 | interpro_description | text | Yes |  |  |
 | interpro_type | character varying(100) | Yes |  |  |
 | signature_type | character varying(100) | Yes |  |  |
 | model_accession | character varying(100) | Yes |  |  |
 | hmm_start | integer | Yes |  |  |
 | hmm_end | integer | Yes |  |  |
 | hmm_length | integer | Yes |  |  |
 | hmm_bounds | character varying(50) | Yes |  |  |
 | envelope_start | integer | Yes |  |  |
 | envelope_end | integer | Yes |  |  |
 | fragment_start | integer | Yes |  |  |
 | fragment_end | integer | Yes |  |  |
 | dc_status | character varying(50) | Yes | 'CONTINUOUS'::character varying |  |
 | binding_site_description | text | Yes |  |  |
 | binding_site_type | character varying(100) | Yes |  |  |
 | binding_site_num_locations | integer | Yes |  |  |
 | binding_position_start | integer | Yes |  |  |
 | binding_position_end | integer | Yes |  |  |
 | binding_residue | character(1) | Yes |  |  |
 | binding_confidence_score | double precision | Yes |  |  |
 | go_accessions | jsonb | Yes |  |  |
 | go_terms | jsonb | Yes |  |  |
 | pathway_database | character varying(100) | Yes |  |  |
 | pathway_accession | character varying(100) | Yes |  |  |
 | pathway_name | character varying(255) | Yes |  |  |
 | xref_name | character varying(100) | Yes |  |  |
 | xref_id_value | character varying(255) | Yes |  |  |
 | library_version | character varying(50) | Yes |  |  |
 | created_at | timestamp without time zone | Yes | CURRENT_TIMESTAMP |  |
 | updated_at | timestamp without time zone | Yes | CURRENT_TIMESTAMP |  |


### LOGAN_PAZY_ACCESSIONS Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | protein_id | text | No |  |  |
 | component | real | Yes |  |  |
 | family | real | Yes |  |  |
 | enzyme | real | Yes |  |  |
 | mutant | real | Yes |  |  |
 | nucleotide_accession | text | Yes |  |  |


### NCBI_METADATA Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | protein_id | integer | No |  |  |
 | genbank_accession_id | text | No |  |  |
 | definition | text | Yes |  |  |
 | organism | text | Yes |  |  |
 | taxonomy | text | Yes |  |  |
 | journal | text | Yes |  |  |
 | collection_date | text | Yes |  |  |
 | country | text | Yes |  |  |


### NICKNAMES_LIST Table

**Description:** Unique Adjustive-Noun Nickname for each protein.primary.key | Adjective + NounFrom: https://gist.github.com/hugsy/8910dc78d208e40de42deb29e62df913#file-english-adjectives-txt

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | nickname | character varying | No |  |  |


### OLD_ACCESSION_PDB_URLS Table

**Description:** Contains the s3 url that stores each protein’s structure according to its accession

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | text | Yes |  |  |
 | filename | text | Yes |  |  |
 | s3_url | text | Yes |  |  |


### PDB_ACCESSIONS Table

**Description:** Describes the pdb_id for each accession, which can be linked in the s3 bucket to the pdb file. It also contains relevant metadata. 

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | pdb_id | character varying | No |  | Accession for the pdb | follows the format of two letters for technique, 8 digits for the batch, then _ and then the rank of the model+
 ex. CF00000001_1 |
 | accession | character varying | Yes |  | accession of the aa sequence | refers to fastaa |
 | technique | character varying | Yes |  | The technique / model used to generate the structure                                                                              +
 ex. X-ray crystallography or AlphaFold3 |
 | relaxed | boolean | Yes |  | Relaxation of side chains to reduce steric clashes |
 | date_created | timestamp with time zone | Yes |  |  |
 | date_entered | timestamp with time zone | No | now() |  |
 | alignment | character varying | Yes |  | Script used for alignment to a reference structure |


### PETADEX_ANCESTRAL_RECONSTRUCTIONS Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | protein_id | integer | No |  |  |
 | script_used | text | No |  |  |
 | daughter_nodes | ARRAY | No |  |  |
 | date_entered | timestamp with time zone | Yes |  |  |


### PETADEX_LOGAN Table

**Description:** This contains all of the enzymes (90% pid centroids) that were discovered from the Logan database and the DIAMOND-hit open reading frames.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | protein_id | integer | No |  | primary.key                                                                                                                               +
                                                                                                                                                                            +
 A protein is an amino acid sequence that is either found from natural diversity: Logan, NCBI NR, or is engineered. |
 | library_id | text | No |  | foreign.key                                                                                                                                  +
                                                                                                                                                                            +
 The SRA library that contains the assembled contig from Logan. |
 | contig_id | bigint | No |  | foreign.key                                                                                                                                 +
                                                                                                                                                                            +
 The assembled contig from Logan that contains the open reading frame. |
 | orf_start | integer | No |  | The start nucleotide of the open reading frame. If the ORF is partial, where the start codon is missing, then the orf_start is 0, 1 or 2. |
 | orf_end | integer | No |  | The end nucleotide of the open reading frame. |
 | orf_type | smallint | No |  | Describes the completeness of the ORF.                                                                                                     +
 0 = complete + positive sense                                                                                                                                              +
 1 = 5' partial + positive sense                                                                                                                                            +
 2 = 3' partial + positive sense                                                                                                                                            +
 3 = 5' and 3' partial + positive sense                                                                                                                                     +
 4 = complete + negative sense                                                                                                                                              +
 5 = 5' partial + negative sense                                                                                                                                            +
 6 = 3' partial + negative sense                                                                                                                                            +
 7 = 5' and 3' partial + negative sense |
 | created_at | timestamp with time zone | No | now() | Automatically sets the timestamp of the entry. |


### PETADEX_LOGAN-SAVE Table

**Description:** This contains all of the enzymes (90% pid centroids) that were discovered from the Logan database and the DIAMOND-hit open reading frames.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | insdc_database | smallint | No |  | The International Nucleotide Sequence Database Collaboration (INSDC) source database.                                                +
 SRR = 0                                                                                                                                                                    +
 DRR = 1                                                                                                                                                                    +
 ERR = 2                                                                                                                                                                    +
  |
 | library_id | integer | No |  | foreign.key                                                                                                                               +
                                                                                                                                                                            +
 The SRA library that contains the assembled contig from Logan. |
 | contig_id | integer | No |  | foreign.key                                                                                                                                +
                                                                                                                                                                            +
 The assembled contig from Logan that contains the open reading frame. |
 | orf_start | integer | No |  | The start nucleotide of the open reading frame. If the ORF is partial, where the start codon is missing, then the orf_start is 0, 1 or 2. |
 | orf_end | integer | No |  | The end nucleotide of the open reading frame. If the ORF is partial, where the stop codon is missing, then the orf_end is -1. |
 | orf_type | smallint | No |  | Describes the completeness of the ORF.                                                                                                     +
 0 = complete + positive sense                                                                                                                                              +
 1 = 5' partial + positive sense                                                                                                                                            +
 2 = 3' partial + positive sense                                                                                                                                            +
 3 = 5' and 3' partial + positive sense                                                                                                                                     +
 4 = complete + negative sense                                                                                                                                              +
 5 = 5' partial + negative sense                                                                                                                                            +
 6 = 3' partial + negative sense                                                                                                                                            +
 7 = 5' and 3' partial + negative sense |
 | protein_id | integer | No |  | primary.key                                                                                                                               +
                                                                                                                                                                            +
 A protein is an amino acid sequence that is either found from natural diversity: Logan, NCBI NR, or is engineered. |
 | date_entered | timestamp with time zone | No | now() |  |


### PETADEX_LOGAN_HMMSCAN Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | id | integer | No | nextval('petadex_logan_hmmscan_id_seq'::regclass) |  |
 | target_name | character varying(255) | Yes |  |  |
 | query_name | character varying(255) | Yes |  |  |
 | full_seq_evalue | character varying(255) | Yes |  |  |
 | best1_domain_evalue | character varying(255) | Yes |  |  |
 | created_at | timestamp without time zone | Yes | CURRENT_TIMESTAMP |  |


### PETADEX_LOGAN_MATCHES Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | parent | text | Yes |  |  |
 | child | text | Yes |  |  |
 | identity | numeric | Yes |  |  |
 | pval | numeric | Yes |  |  |


### PETADEX_NR Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | protein_id | integer | No |  | primary.key                                                                        +
                                                                                                                     +
 A protein is an amino acid sequence that is either found from natural diversity: Logan, NCBI NR, or is engineered. |
 | genbank_accession_id | character varying(16) | No |  | foreign.key                                                +
                                                                                                                     +
 The genbank protein accession from PETadex NR. |
 | date_entered | timestamp with time zone | No | now() |  |


### PETADEX_SYNTHETIC Table

**Description:** Contains the amino acid sequences of proteins (synthetic proteins) derived from natural proeins.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | protein_id | integer | No |  | primary.key                                                                                                                                                              +
                                                                                                                                                                                                           +
 A protein is an amino acid sequence that is either found from natural diversity: Logan, NCBI NR, or is engineered. |
 | wildtype_protein_id | ARRAY | Yes |  | The natural protein sequences that the synthetic protein was derived from. The first listed protein is the amino acid sequence that the genotype is applied to. |
 | genotype | text | No |  | HGVS nomenclature describing changes applied to a natural amino acid sequence to produce the synthetic protein amino acid sequence. |
 | genotype_description | text | No |  | Brief description of the genotype / mutations made to the natural amino acid sequence. |
 | engineering_method | text | No |  | The method/script used to create/engineer the amino acid sequence. |
 | date_entered | timestamp with time zone | No | now() |  |
 | parent_accessions | ARRAY | Yes |  |  |


### PLATE_DATA Table

**Description:** This table contains all of the output readings from plate assays.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | id | integer | No | nextval('plate_data_id_seq'::regclass) | primary.key |
 | gene | character varying | No |  | Refers to the gene that was measured |
 | plate | character varying | No |  | Refers to the plate identifier |
 | plasmid | character varying | Yes |  | Plasmid expressing the gene |
 | column | integer | Yes |  | Column of the well |
 | row | integer | Yes |  | Row of the well |
 | normalization_method | character varying | No | 'raw'::character varying | The script name that normalized the data: default = "raw" |
 | readout_value | real | Yes |  | Measured value of the well |
 | colony_size | real | Yes |  | Size of the colony |
 | date_entered | timestamp with time zone | No | now() | Auto |
 | measurement_type | character varying | Yes |  | The type of measurement the readout value corresponds to |


### PLATE_METADATA Table

**Description:** Relevant metadata for each plate assay, corresponds to plate_data

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | plate | character varying | No |  | Unique plate identifier with 2 letters (refers to the assay name) and 5 numbers (refers to order of plate creation) ex. HA00001 |
 | exp_id | character varying | Yes |  | Name of the experiment the plate was included in |
 | exp_description | character varying | Yes |  | A brief description of the experiment |
 | media | character varying | Yes |  | Unique media identifier |
 | timepoint_hours | real | Yes |  | Time read after pinning |
 | temp_celsius | real | Yes |  | Temperature of plate, if constant |
 | ph | real | Yes |  | pH of the media, if constant |
 | organism | character varying | Yes |  | Organism expressing the plasmid |
 | control_genes | ARRAY | Yes |  | List of genes acting as the controls |
 | operator | character varying | Yes |  | Who was in charge of the plate |
 | date_created | timestamp with time zone | Yes |  | Plate pinning date |
 | date_read | timestamp with time zone | Yes |  | Plate readout date |
 | date_entered | timestamp with time zone | No | now() | Auto |


### PREDICTED_SIGNAL_SEQUENCE Table

**Description:** Signal peptide cleavage site of sequences from fastaa table predicted using SignalP 6.0

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | id | integer | No | nextval('predicted_signal_sequence_id_seq'::regclass) |  |
 | accession | text | Yes |  | Unique accession of the sequence |
 | organism | text | Yes |  | Organism type selected in SignalP 6.0 to guide prediction (Eukarya/Other) |
 | signal | text | Yes |  | Type of signal sequence predited by SignalP 6.0                                   +
 Possible signal for "Eukarya": SP(Sec/SPI), OTHER                                                            +
 Possible signal for "Other": SP(Sec/SPI), LIPO(Sec/SPII), TAT(Tat/SPI), TATLIPO(Tat/SPII), PILIN(Sec/SPIII) |
 | cleave_after | text | Yes |  | The site after which cleavage occurs |
 | p(signal) | double precision | Yes |  | Probability of the predicted signal type |
 | p(cleavage) | double precision | Yes |  | Probability of the predicted cleavage site |
 | script | text | Yes |  | Bash script used to automatically run the signal sequence prediction |
 | date_entered | timestamp with time zone | Yes | now() | Automatically generated |


### PROTEIN_FASTAA Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | protein_id | integer | No |  | primary.key                                                                           +
                                                                                                                        +
 A protein is an amino acid sequence that is either found from natural diversity: Logan, NCBI NR, or is engineered. |
 | translated_sequence | text | No |  | The nucleotide sequence of the open reading frame translated into amino acids. |


### PROTEIN_SOURCES Table

**Description:** The source database that the protein was discovered from. The source database in this table will direct which table the accession/orf should be taken from.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | protein_id | integer | No |  | primary.key                                                                        +
                                                                                                                     +
 A protein is an amino acid sequence that is either found from natural diversity: Logan, NCBI NR, or is engineered. |
 | source_database | smallint | No |  | The source database that was used for the homology search.                   +
 0 = BlastNR                                                                                                         +
 1 = Logan 1.0 |


### PROTEIN_TAXONOMY Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | protein_id | integer | No |  | primary.key                                                                        +
                                                                                                                     +
 A protein is an amino acid sequence that is either found from natural diversity: Logan, NCBI NR, or is engineered. |
 | component | smallint | Yes |  |  |
 | family | integer | Yes |  |  |
 | family_pid | numeric | Yes |  |  |
 | enzyme | integer | No |  |  |
 | enzyme_pid | numeric | Yes |  |  |
 | date_entered | timestamp with time zone | No | now() |  |


### SEQ_COLLECTIONS Table

**Description:** Contains the dataset that each sequence is associated with [pulled from]

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | collection | text | No |  | primary.key | Experiment / collection name |
 | accession_list | ARRAY | No |  | All accessions within the collection ['{name}', '{name}', {...}] |
 | created_at | timestamp with time zone | No | now() | Auto |


### SPATIAL_REF_SYS Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | srid | integer | No |  |  |
 | auth_name | character varying(256) | Yes |  |  |
 | auth_srid | integer | Yes |  |  |
 | srtext | character varying(2048) | Yes |  |  |
 | proj4text | character varying(2048) | Yes |  |  |


### SYNTHESIZED_CONSTRUCTS Table

**Description:** Contains the vectors used to produce a synthetic protein, whose activity has been validated in a wet lab experiment.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | construct_id | integer | No | nextval('construct_id_seq'::regclass) | Primary key.                                                                                                                                                                                                                            +
 Unique identifier for plasmids cloned with the genes of synthetic proteins. The identifier is an integer. |
 | plasmid | character varying | Yes |  | The name of the plasmid backbone that the gene for the synthetic protein was cloned into.  |
 | protein_id | integer | Yes |  | Foreign key to table "protein_sources".                                                                                                                                                                                                                                       +
 The protein that corresponds to the translated open reading frame of the plasmid. |
 | codon_optimized_organism | character varying | Yes |  | The organism that the gene of the synthetic protein was optimized for. |
 | nt_gene_orf | character varying | Yes |  | The main nucleotide sequence of the open reading frame of the plasmid. This is the reverse translated sequence of the synthetic protein. The nucleotide sequence may include a portion of the backbone if that sequence is present within the open reading frame. |
 | date_entered | timestamp with time zone | Yes | now() | Automatically enters the current date. |
 | temp_accession | text | Yes |  |  |
 | temp_gene | text | Yes |  |  |


### TEMP_LOGAN_ANCESTRAL Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | character varying | Yes |  |  |
 | protein_id | bigint | Yes |  |  |


### TEMP_LOGAN_GENBANK Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | character varying | Yes |  |  |
 | protein_id | integer | Yes |  |  |


### TEMP_LOGAN_LOGAN Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | character varying | Yes |  |  |
 | aa_sequence | character varying | Yes |  |  |


### TEMP_LOGAN_SYNTHETIC Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | protein_id | bigint | Yes |  |  |
 | accession | character varying | Yes |  |  |
 | source | character varying | Yes |  |  |
 | genotype | character varying | Yes |  |  |
 | genotype_description | character varying | Yes |  |  |
 | parent_accessions | ARRAY | Yes |  |  |


### TEMP_LOGAN_UNIPROT Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | character varying | Yes |  |  |
 | aa_sequence | character varying | Yes |  |  |
 | source | character varying | Yes |  |  |
 | date_entered | timestamp with time zone | Yes |  |  |
 | genotype | character varying | Yes |  |  |
 | genotype_description | character varying | Yes |  |  |
 | synthetic | boolean | Yes |  |  |
 | parent_accessions | ARRAY | Yes |  |  |
 | parent_genes | ARRAY | Yes |  |  |
 | synonyms | ARRAY | Yes |  |  |
 | in_gene_metadata | boolean | Yes |  |  |


### UPDATE_PLATE_DATA Table

**Description:** This table contains all of the output readings from plate assays.

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | well_id | integer | No | nextval('well_id_seq'::regclass) | Primary key.                                                                                 +
 A unique identifier for the measurement taken/calculated from a plate assay. |
 | construct_id | integer | No |  | Foreign key to table "synthesized_constructs".                                                                          +
 Unique identifier for plasmids cloned with the genes of synthetic proteins. |
 | plate_id | character varying(7) | No |  | Foreign key to table "plate_metadata".                                                                         +
 The unique identifier for a plate measurement at a give time. |
 | column | integer | Yes |  | The physical column of the well within the plate. |
 | row | integer | Yes |  | The physical row of the well within the plate. |
 | readout_value | real | No |  | The measured value of the given well. The datatype being measured is held in the column "readout_type". |
 | readout_type | character varying | No |  | The type of data that is being measured, specifying any modifications made to the data.                       +
 ex. melting temperature |
 | modification_script | character varying | Yes |  | The script used to modify the measurement, held within the GitHub repository "petadex/root/scripts". |
 | date_entered | timestamp with time zone | No | now() | Automatically enters the current date. |


### VARIANT_DICTIONARY Table

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | enzyme_id | integer | Yes |  |  |
 | library_id | integer | Yes |  |  |
 | contig_id | integer | Yes |  |  |
 | genbank_accession_id | character varying(16) | Yes |  |  |
 | variant_id | integer | No | nextval('variant_id_seq'::regclass) |  |
 | enzyme_pid | numeric | Yes |  |  |


## Materialized Views

### ACCESSION_ACTIVITY_VIEW Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | plasmid | character varying | Yes |  |  |
 | readout_value | real | Yes |  |  |
 | timepoint_hours | real | Yes |  |  |
 | gene | character varying | Yes |  |  |
 | plate | character varying | Yes |  |  |
 | column | integer | Yes |  |  |
 | row | integer | Yes |  |  |
 | media | character varying | Yes |  |  |
 | exp_name | character varying | Yes |  |  |
 | accession | character varying | Yes |  |  |
 | source | character varying | Yes |  |  |
 | synonyms | character varying[] | Yes |  |  |


### ENZYME_FAMILY_SUMMARY Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | family_id | integer | Yes |  |  |
 | centroid_accession | character varying(16) | Yes |  |  |
 | variant_count | bigint | Yes |  |  |
 | component_count | bigint | Yes |  |  |
 | avg_identity | numeric | Yes |  |  |


### ENZYME_METADATA_EXPLORER Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | enzyme_id | integer | Yes |  |  |
 | genbank_accession_id | character varying(16) | Yes |  |  |
 | translated_sequence | text | Yes |  |  |
 | library_id | character varying | Yes |  |  |
 | contig_id | integer | Yes |  |  |
 | orf_start | integer | Yes |  |  |
 | orf_end | integer | Yes |  |  |
 | orf_type | smallint | Yes |  |  |
 | orf_type_description | text | Yes |  |  |
 | family | integer | Yes |  |  |
 | family_pid | numeric(4,1) | Yes |  |  |
 | component | smallint | Yes |  |  |
 | logan_protein_id | text | Yes |  |  |
 | logan_nucleotide_accession | text | Yes |  |  |
 | biosample | text | Yes |  |  |
 | organism | text | Yes |  |  |
 | bioproject | text | Yes |  |  |
 | country | text | Yes |  |  |
 | continent | text | Yes |  |  |
 | geographic_location | text | Yes |  |  |
 | coordinates | geometry | Yes |  |  |
 | elevation | numeric | Yes |  |  |
 | biome | text | Yes |  |  |
 | location_confidence | numeric | Yes |  |  |


### ENZYME_STATS_OVERVIEW Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | total_enzymes | bigint | Yes |  |  |
 | total_families | bigint | Yes |  |  |
 | total_components | bigint | Yes |  |  |
 | total_variants | bigint | Yes |  |  |


### FAMILY_ATLAS Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | family_id | integer | Yes |  |  |
 | umap_x | double precision | Yes |  |  |
 | umap_y | double precision | Yes |  |  |
 | family_size | integer | Yes |  |  |
 | genbank_accession_id | text | Yes |  |  |
 | definition | text | Yes |  |  |
 | organism | text | Yes |  |  |
 | taxonomy | text | Yes |  |  |
 | journal | text | Yes |  |  |
 | collection_date | text | Yes |  |  |
 | country | text | Yes |  |  |


### FAMILY_REPRESENTATIVES Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | family_id | integer | Yes |  |  |
 | accession | character varying(16) | Yes |  |  |
 | sequence | text | Yes |  |  |


### LOGAN_MATCH_NODES_UNIQUE Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | parent | text | Yes |  |  |
 | child | text | Yes |  |  |
 | identity | numeric | Yes |  |  |
 | pval | numeric | Yes |  |  |


### PLATE_ACTIVITY_VIEW Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | id | integer | Yes |  |  |
 | gene | character varying | Yes |  |  |
 | plate | character varying | Yes |  |  |
 | readout_value | real | Yes |  |  |
 | measurement_type | character varying | Yes |  |  |
 | normalization_method | character varying | Yes |  |  |
 | colony_size | real | Yes |  |  |
 | row | integer | Yes |  |  |
 | column | integer | Yes |  |  |
 | plasmid | character varying | Yes |  |  |
 | exp_id | character varying | Yes |  |  |
 | exp_description | character varying | Yes |  |  |
 | media | character varying | Yes |  |  |
 | timepoint_hours | real | Yes |  |  |
 | temp_celsius | real | Yes |  |  |
 | ph | real | Yes |  |  |
 | organism | character varying | Yes |  |  |
 | control_genes | character varying[] | Yes |  |  |
 | operator | character varying | Yes |  |  |
 | date_created | timestamp with time zone | Yes |  |  |
 | date_read | timestamp with time zone | Yes |  |  |
 | data_date_entered | timestamp with time zone | Yes |  |  |
 | metadata_date_entered | timestamp with time zone | Yes |  |  |


### WITH_SRA_AND_BIOSAMPLE_LOC_METADATA Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | character varying | Yes |  |  |
 | biosample | text | Yes |  |  |
 | organism | text | Yes |  |  |
 | bioproject | text | Yes |  |  |
 | geo_loc_name_country_calc | text | Yes |  |  |
 | geo_loc_name_country_continent_calc | text | Yes |  |  |
 | geo_loc_name_sam | text | Yes |  |  |
 | lat_lon | geometry | Yes |  |  |
 | elevation | numeric | Yes |  |  |
 | country | text | Yes |  |  |
 | biome | text | Yes |  |  |
 | confidence | numeric | Yes |  |  |


### WITH_SRA_METADATA Materialized View

**Description:** No description available

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | character varying | Yes |  |  |
 | aa_sequence | character varying | Yes |  |  |
 | source | character varying | Yes |  |  |
 | date_entered | timestamp with time zone | Yes |  |  |
 | genotype | character varying | Yes |  |  |
 | genotype_description | character varying | Yes |  |  |
 | synthetic | boolean | Yes |  |  |
 | parent_accessions | character varying[] | Yes |  |  |
 | parent_genes | character varying[] | Yes |  |  |
 | synonyms | character varying[] | Yes |  |  |
 | acc | text | Yes |  |  |
 | sample_acc | text | Yes |  |  |
 | biosample | text | Yes |  |  |
 | organism | text | Yes |  |  |
 | sra_study | text | Yes |  |  |
 | release_date | timestamp without time zone | Yes |  |  |
 | bioproject | text | Yes |  |  |
 | biosamplemodel_sam | text | Yes |  |  |
 | collection_date_sam | date | Yes |  |  |
 | geo_loc_name_country_calc | text | Yes |  |  |
 | geo_loc_name_country_continent_calc | text | Yes |  |  |
 | geo_loc_name_sam | text | Yes |  |  |


### WITH_STAT_DATA Materialized View

**Description:** petadex sequences labeled with sra stat data

| Column | Type | Nullable | Default | Comment |
|--------|------|----------|---------|---------|
 | accession | character varying | Yes |  |  |
 | names | text[] | Yes |  |  |
 | kmer_percs | numeric[] | Yes |  |  |


