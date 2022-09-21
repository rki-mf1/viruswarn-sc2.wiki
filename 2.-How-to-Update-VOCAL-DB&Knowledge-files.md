# VOCAL Ecosystem

## Report

```bash
python  vocal/Reporter.py  \
        -s vocal-alerts-samples-all.csv \
        -c vocal-alerts-clusters-summaries-all.csv \
        -o vocal-report.html \
        --from_date $VOCAL_LOOKBACK \
        --to_date $VOCAL_SELECTED_DATE
```

## Selector
Selector tool offer two functionalites to aid processing in VOCAL.
* A. 'select-desh' command

    ⚠️**Note**: This tool works only for the autopilot system.!!⚠️

    This tool is used to select a fasta file with a given date range, and it will output a result in a merged fasta file.  
    Two important arguments are required. 

    * '`-s`', A start date.
    * '`-e`', Number of day we want to look back.

    For example;  we will select 2021-11-08 and use a 5-day lookback (`-s 2021-11-08 -e 5`). This will give results; 2021-11-08 2021-11-07 2021-11-06 2021-11-05 2021-11-04 2021-11-03 2021-11-02

    Example command;
    ```bash
    python Selector.py select-desh -i ~/wissdaten/MF1_SC2_Backup/sc2/incoming/desh -o output/ -s 2021-11-08 -e 35
    ```
* B. 'convert-covSonar' command

    This tool convert covSonar output (from match command) into Vocal format which can be used in detection.
    
    Requreid argument;
    * `-i`, Input file from covSonar output (*match command)
    * `-o`, Output file (e.g., variants_with_phenotype_sc2-global.tsv)')
    * `-a`, Vocal DB, please use "sc2-vocal/data/table_cov2_mutations_annotation.tsv",

    Optional argument;
    *  `--cpus`, Number of cpus to use (default: 1)
  
    Example command;
    ```bash
    python vocal/Selector.py  convert-covSonar -i covSonar.match.tsv -a data/table_cov2_mutations_annotation.tsv -o table_cov2_mutations_annotation.tsv --cpus 80
    ```

## Update the VOCAL's Knowledge base 

This tool is used to update VOCAL annotation database. Currently, we only support 
* [NetaZuckerman](https://github.com/NetaZuckerman/covid19/blob/master/mutationsTable.xlsx) source
* []

We can provide `--online` tag, the program  will try to download the latest files from sources.

Example command;

To create a new annotation file.
```bash
python  vocal/update.vocalDB.py --online  -o table_cov2_mutations_annotation.tsv
```

If we want to update our table_cov2_mutations_annotation.tsv, just provide the old table_cov2_mutations_annotation.tsv in -i tag.
```bash
python vocal/update.vocalDB.py --online -i data/table_cov2_mutations_annotation.tsv  \
--out_file data/table_cov2_mutations_annotation.tsv
```

If we want to update our table_cov2_mutations_annotation.tsv without download from source (manually download)
```bash
python vocal/update.vocalDB.py -i data/table_cov2_mutations_annotation.tsv  \
-n ../vocal-test-annotation_DB/NetaZuckerman_mutationsTable.xlsx  \
-t ../vocal-test-annotation_DB/Tabelle_VOC-PCR-Finder.xlsx  \
--out_file data/table_cov2_mutations_annotation.tsv
```

## Update the Parent-Child Lineage.

We use parent-child information from [Pango-designation](https://github.com/cov-lineages/pango-designation/) Github. The script requires `lineags.csv` and `alias_key.json` files from Pango-designation Github to reconstruct the information.

Example command;
```bash
python update.lineages.py -l lineags.csv -a alias_key.json -o lineages.all.tsv
```

or automatically download  
```bash
python update.lineages.py --online -o lineages.all.tsv
```
