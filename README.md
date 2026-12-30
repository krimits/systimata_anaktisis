# systimata_anaktisis

Ανάκτηση παρόμοιων ερωτήσεων στη συλλογή IR2026 (CQADupStack-English) με Elasticsearch.

## Φάση 2: επέκταση ερωτημάτων με WordNet

Αποτελέσματα στο k = 50 (όλα τα k στο `phase2/results_phase2.csv`):

| Σενάριο | num_rel_ret | MAP | P@5 |
|---|---:|---:|---:|
| Baseline (Φάση 1) | 1410 | 0.3225 | 0.1046 |
| 1α: `synonym_graph`, ουσιαστικά | 1132 | 0.2184 | 0.0744 |
| 1β: `synonym_graph`, ρήματα | 1163 | 0.2385 | 0.0787 |
| 2α: NLTK, ίσο βάρος | 1306 | 0.2799 | 0.0924 |
| 2β: NLTK, βάρος 0.1 | 1408 | 0.3242 | 0.1054 |

### Εκτέλεση

1. Βάλτε τα `documents.jsonl`, `queries.jsonl` και `qrels.txt` στον φάκελο `phase2/`.
2. Αντιγράψτε τα `wn_s_nouns.pl` και `wn_s_verbs.pl` στον φάκελο `config/analysis` του Elasticsearch.
3. Ξεκινήστε το Elasticsearch στο `http://localhost:9200`, χωρίς έλεγχο ταυτότητας.
4. Στο notebook, ορίστε στο `TREC_EVAL` τη διαδρομή του trec_eval (π.χ. `trec_eval.exe`).
5. Εκτελέστε όλα τα κελιά του `phase2/phase2_solution.ipynb`. Χρειάζεται περίπου ένα λεπτό.

Δοκιμάστηκε σε Elasticsearch 8.19.25 και 9.5.7, με τα ίδια αποτελέσματα.
