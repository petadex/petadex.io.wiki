# API Documentation

REST API for the PETadex plastic-degrading enzyme database. Query protein sequences, physicochemical features, structures, experimental data, and environmental metadata. Auto-generated to track database schema dependencies.

This documentation is automatically generated from the route files and shows which database tables and columns each endpoint depends on. This helps identify breaking changes when the database schema evolves.

---

**Auto-generated**: 2026-01-09
**Purpose**: Maps API endpoints to database tables/columns to identify breaking changes

---

## Quick Reference

| Endpoint | Method | Tables |
|----------|--------|--------|
| `/api/aa-seq-features/` | GET | aa_seq_features |
| `/api/aa-seq-features/:accession` | GET | aa_seq_features |
| `/api/fastaa/` | GET | with_sra_and_biosample_loc_metadata, fastaa |
| `/api/fastaa/:accession` | GET | with_sra_and_biosample_loc_metadata, fastaa |
| `/api/gene-details/:accession/header` | GET | with_sra_and_biosample_loc_metadata |
| `/api/gene-details/:accession/origin` | GET | with_sra_and_biosample_loc_metadata |
| `/api/gene-details/:accession/synthesized` | GET | with_sra_metadata |
| `/api/gene-details/:accession/research` | GET | with_sra_metadata |
| `/api/gene-details/:accession` | GET | with_sra_metadata, with_sra_and_biosample_loc_metadata |
| `/api/gene-metadata/` | GET | gene_metadata |
| `/api/gene-metadata/:gene` | GET | gene_metadata |
| `/api/gene-metadata/by-accession/:accession` | GET | gene_metadata |
| `/api/pdb/accession/:accession` | GET | pdb_accessions |
| `/api/pdb/:pdb_id` | GET | pdb_accessions |
| `/api/plate-data/gene/:gene/average` | GET | plate_data, plate_metadata |
| `/api/plate-data/gene/:gene` | GET | plate_data |

---

## AaSeqFeatures Routes

Base: `/api/aa-seq-features`

### GET `/api/aa-seq-features/`

**Tables**: aa_seq_features

**Columns**:
- `aa_seq_features`: *

<details>
<summary>SQL Query</summary>

```sql
SELECT * FROM aa_seq_features ORDER BY accession ASC
```
</details>

---

### GET `/api/aa-seq-features/:accession`

**Parameters**: `accession`

**Tables**: aa_seq_features

**Columns**:
- `aa_seq_features`: *

<details>
<summary>SQL Query</summary>

```sql
SELECT * FROM aa_seq_features WHERE accession = $1
```
</details>

---

## Fastaa Routes

Base: `/api/fastaa`

### GET `/api/fastaa/`

**Tables**: with_sra_and_biosample_loc_metadata, fastaa

**Columns**:
- `f`: accession, aa_sequence, source, synonyms, date_entered, in_gene_metadata
- `m`: accession

<details>
<summary>SQL Query</summary>

```sql
SELECT
        f.accession,
        f.aa_sequence as sequence,
        f.source,
        f.synonyms,
        f.date_entered,
        f.in_gene_metadata,
        EXISTS(
          SELECT 1
          FROM with_sra_and_biosample_loc_metadata m
          WHERE m.accession = f.accession
        ) as in_sra_metadata
      FROM fastaa f
      ORDER BY f.accession ASC
```
</details>

---

### GET `/api/fastaa/:accession`

**Parameters**: `accession`

**Tables**: with_sra_and_biosample_loc_metadata, fastaa

**Columns**:
- `f`: accession, aa_sequence, source, synonyms, date_entered, in_gene_metadata
- `m`: accession

<details>
<summary>SQL Query</summary>

```sql
SELECT
        f.accession,
        f.aa_sequence as sequence,
        f.source,
        f.synonyms,
        f.date_entered,
        f.in_gene_metadata,
        EXISTS(
          SELECT 1
          FROM with_sra_and_biosample_loc_metadata m
          WHERE m.accession = f.accession
        ) as in_sra_metadata
      FROM fastaa f
      WHERE f.accession = $1
```
</details>

---

## GeneDetails Routes

Base: `/api/gene-details`

### GET `/api/gene-details/:accession/header`

**Parameters**: `accession`

**Tables**: with_sra_and_biosample_loc_metadata

**Columns**:
- `w`: accession, geo_loc_name_country_calc

<details>
<summary>SQL Query</summary>

```sql
SELECT 
        w.accession,
        w.geo_loc_name_country_calc as origin_country
      FROM with_sra_and_biosample_loc_metadata w
      WHERE w.accession = $1
      LIMIT 1
```
</details>

---

### GET `/api/gene-details/:accession/origin`

**Parameters**: `accession`

**Tables**: with_sra_and_biosample_loc_metadata

**Columns**:
- `w`: accession, geo_loc_name_country_calc, geo_loc_name_country_continent_calc, biome, organism, elevation, lat_lon, geo_loc_name_sam

<details>
<summary>SQL Query</summary>

```sql
SELECT
        w.accession,
        w.geo_loc_name_country_calc as country,
        w.geo_loc_name_country_continent_calc as continent,
        w.biome,
        w.organism as source_organism,
        w.elevation,
        CASE
          WHEN w.lat_lon IS NOT NULL THEN ST_Y(w.lat_lon)
          ELSE NULL
        END as latitude,
        CASE
          WHEN w.lat_lon IS NOT NULL THEN ST_X(w.lat_lon)
          ELSE NULL
        END as longitude,
        w.geo_loc_name_sam as location_name
      FROM with_sra_and_biosample_loc_metadata w
      WHERE w.accession = $1
      LIMIT 1
```
</details>

---

### GET `/api/gene-details/:accession/synthesized`

**Parameters**: `accession`

**Tables**: with_sra_metadata

**Columns**:
- `w`: accession, aa_sequence, source, genotype, genotype_description, synthetic, parent_accessions, parent_genes, synonyms

<details>
<summary>SQL Query</summary>

```sql
SELECT 
        w.accession,
        w.aa_sequence,
        w.source,
        w.genotype,
        w.genotype_description,
        w.synthetic,
        w.parent_accessions,
        w.parent_genes,
        w.synonyms
      FROM with_sra_metadata w
      WHERE w.accession = $1
```
</details>

---

### GET `/api/gene-details/:accession/research`

**Parameters**: `accession`

**Tables**: with_sra_metadata

**Columns**:
- `w`: accession, bioproject, biosample, acc, sra_study, release_date, organism, biosamplemodel_sam

<details>
<summary>SQL Query</summary>

```sql
SELECT 
        w.accession,
        w.bioproject,
        w.biosample,
        w.acc as sra_accession,
        w.sra_study,
        w.release_date,
        w.organism,
        w.biosamplemodel_sam as biosample_model
      FROM with_sra_metadata w
      WHERE w.accession = $1
      LIMIT 1
```
</details>

---

### GET `/api/gene-details/:accession`

**Parameters**: `accession`

**Tables**: with_sra_metadata, with_sra_and_biosample_loc_metadata

**Columns**:
- `s`: accession, aa_sequence, source, genotype, genotype_description, synthetic, parent_accessions, parent_genes, synonyms, bioproject, biosample, acc, sra_study, release_date, organism, biosamplemodel_sam, geo_loc_name_country_calc, geo_loc_name_country_continent_calc, collection_date_sam, geo_loc_name_sam
- `l`: biome, elevation, lat_lon, accession

<details>
<summary>SQL Query</summary>

```sql
SELECT
        s.accession,
        s.aa_sequence,
        s.source,
        s.genotype,
        s.genotype_description,
        s.synthetic,
        s.parent_accessions,
        s.parent_genes,
        s.synonyms,
        s.bioproject,
        s.biosample,
        s.acc as sra_accession,
        s.sra_study,
        s.release_date,
        s.organism,
        s.biosamplemodel_sam as biosample_model,
        s.geo_loc_name_country_calc as country,
        s.geo_loc_name_country_continent_calc as continent,
        s.collection_date_sam as collection_date,
        s.geo_loc_name_sam as location_name,
        l.biome,
        l.elevation,
        CASE
          WHEN l.lat_lon IS NOT NULL THEN ST_Y(l.lat_lon)
          ELSE NULL
        END as latitude,
        CASE
          WHEN l.lat_lon IS NOT NULL THEN ST_X(l.lat_lon)
          ELSE NULL
        END as longitude
      FROM with_sra_metadata s
      LEFT JOIN with_sra_and_biosample_loc_metadata l ON s.accession = l.accession
      WHERE s.accession = $1
      LIMIT 1
```
</details>

---

## GeneMetadata Routes

Base: `/api/gene-metadata`

### GET `/api/gene-metadata/`

**Tables**: gene_metadata

<details>
<summary>SQL Query</summary>

```sql
SELECT 
        gene, 
        nickname, 
        accession, 
        orf_nt_sequence, 
        left_homology_arm, 
        right_homology_arm, 
        batch, 
        date_entered, 
        genetic_code 
      FROM gene_metadata 
      ORDER BY gene ASC
```
</details>

---

### GET `/api/gene-metadata/:gene`

**Parameters**: `gene`

**Tables**: gene_metadata

<details>
<summary>SQL Query</summary>

```sql
SELECT 
        gene, 
        nickname, 
        accession, 
        orf_nt_sequence, 
        left_homology_arm, 
        right_homology_arm, 
        batch, 
        date_entered, 
        genetic_code 
      FROM gene_metadata 
      WHERE gene = $1
```
</details>

---

### GET `/api/gene-metadata/by-accession/:accession`

**Parameters**: `accession`

**Tables**: gene_metadata

<details>
<summary>SQL Query</summary>

```sql
SELECT 
        gene, 
        nickname, 
        accession, 
        orf_nt_sequence, 
        left_homology_arm, 
        right_homology_arm, 
        batch, 
        date_entered, 
        genetic_code 
      FROM gene_metadata 
      WHERE accession = $1
      ORDER BY gene ASC
```
</details>

---

## Pdb Routes

Base: `/api/pdb`

### GET `/api/pdb/accession/:accession`

**Parameters**: `accession`

**Tables**: pdb_accessions

<details>
<summary>SQL Query</summary>

```sql
SELECT pdb_id, accession, technique, relaxed, date_created, alignment
       FROM pdb_accessions
       WHERE accession = $1
       ORDER BY date_created DESC
       LIMIT 1
```
</details>

---

### GET `/api/pdb/:pdb_id`

**Parameters**: `pdb_id`

**Tables**: pdb_accessions

<details>
<summary>SQL Query</summary>

```sql
SELECT pdb_id, accession, technique, relaxed, date_created, alignment
       FROM pdb_accessions
       WHERE pdb_id = $1
```
</details>

---

## PlateData Routes

Base: `/api/plate-data`

### GET `/api/plate-data/gene/:gene/average`

**Parameters**: `gene`

**Tables**: plate_data, plate_metadata

**Columns**:
- `pd`: plate, readout_value, measurement_type, gene
- `pm`: timepoint_hours, temp_celsius, ph, media, organism, exp_id, exp_description, date_created, date_read, plate

<details>
<summary>SQL Query</summary>

```sql
SELECT
        pd.plate,
        AVG(pd.readout_value) as average_readout,
        COUNT(*) as sample_count,
        pd.measurement_type,
        pm.timepoint_hours,
        pm.temp_celsius,
        pm.ph,
        pm.media,
        pm.organism,
        pm.exp_id,
        pm.exp_description,
        pm.date_created,
        pm.date_read
      FROM plate_data pd
      LEFT JOIN plate_metadata pm ON pd.plate = pm.plate
      WHERE pd.gene = $1 AND pd.readout_value IS NOT NULL
      GROUP BY pd.plate, pd.measurement_type, pm.timepoint_hours, pm.temp_celsius,
               pm.ph, pm.media, pm.organism, pm.exp_id, pm.exp_description,
               pm.date_created, pm.date_read
      ORDER BY pm.timepoint_hours, pd.plate
```
</details>

---

### GET `/api/plate-data/gene/:gene`

**Parameters**: `gene`

**Tables**: plate_data

<details>
<summary>SQL Query</summary>

```sql
SELECT 
        id,
        gene,
        plate,
        plasmid,
        column,
        row,
        normalization_method,
        readout_value,
        colony_size,
        date_entered,
        measurement_type
      FROM plate_data 
      WHERE gene = $1
      ORDER BY plate, row, column
```
</details>

---

---

*Generated by GitHub Actions on every route change*
