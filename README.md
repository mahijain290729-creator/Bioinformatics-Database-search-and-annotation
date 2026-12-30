# Bioinformatics-Database-search-and-annotation
# BLAST Search of Human Haemoglobin Beta

## Aim
To find protein sequences similar to human haemoglobin beta (NP_000509.1) and interpret the matches.

## Search parameters
- Program: blastp (NCBI web BLAST)
- BLAST version: 2.17.0
- Search date: 30 December 2026
- Database: UniProtKB/Swiss-Prot (posted 17 December 2026; 488,044 sequences; 186,244,593 letters)
- E-value threshold: 0.05
- Word size: 5
- Matrix: BLOSUM62
- Gap costs: existence 11, extension 1
- Compositional adjustment: conditional compositional score matrix adjustment
- Low complexity filter: off
- Max target sequences: 100

## Interpretation
The top 10 hits are all haemoglobin beta from primates, with 100% query cover, E-values of 1e-100 or lower and 95.24-100% identity.

- The top hit, human P68871.2, matches the query with 100% identity, which confirms its identity.
- Gorilla is next at 99.32%. The monkeys in the table share 95.24-96.60%.
- This shows that beta globin is highly conserved among these primates.
- The consistent annotation across these strong matches supports the query being haemoglobin beta, involved in oxygen transport.

## Limitations
The annotation table covers only the top 10 hits, so it does not compare other human globins. Function is inferred from sequence similarity and was not tested in a laboratory.

## Files
- `query.fasta`: query sequence
- `blast_results.txt`: full search output
- `hit_table.csv`: all hits
- `annotation_table.csv`: annotated top 10 hits
