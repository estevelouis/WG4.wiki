### 1 Extract texts from jsonl into txt

`make jsonl_to_word2vec_format`

the *.jsonl files under data/*, starting with the two letters of the language.
It builds a *.txt with TARGET_NUMBER_DOCUMENTS (defined in the makefile, default 1M) documents (a "document" being a line in JSONL) and trains a W2V on it, and stores it under word2vec/bin/*.bin, starting with the two letters of the language.

### 2 Train word2vec for each language

It requires https://github.com/dav/word2vec under word2vec. To to this by

`make setup_word2vec_learner`

or

```json
git clone https://github.com/dav/word2vec.git
cd word2vec
make build
```

In our case, we adopt the training algorithm **`cbow`** (Continuous Bag of Words) and each word vector will have `100` dimensions.

### 3 diversity

**device-specific parameters**

`ENABLE_AVX256=1` vectorises computation on machines that can do it.

`NUM_ROW_THREADS`, `NUM_MATRIX_THREADS`, and `ROW_GENERATION_BATCH_SIZE` to the number of threads on the device you have for maximum performance.

**diversity functions**

For the non-disparity run, set `ENABLE_DISPARITY_FUNCTIONS` to 0 and `ENABLE_NON_DISPARITY_FUNCTIONS` to 1, and the opposite for the disparity run.

I've also added the ability to take snapshots at logarithmic intervals instead of linear, if we really want to go all the way for language with massive amounts of data.

**data parameters**

DOCUMENT_COUNT_RECOMPUTE_STEP = 1
DOCUMENT_RECOMPUTE_STEP_USE_LOG10 = 1
DOCUMENT_COUNT_RECOMPUTE_STEP_LOG10 = 0.1