
# Compilation

Error: too few arguments or incompatible arguments when `make measurement_standard`

```
gcc --version
gcc (SUSE Linux) 7.5.0
Copyright (C) 2017 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.

mkdir -p bin
gcc -std=c99 -Wall -Wextra -Wformat -Wformat-security -Isrc/include -O3 -DNUM_ROW_THREADS=4 -DNUM_MATRIX_THREADS=4 -DENABLE_STIRLING=0 -DENABLE_RICOTTA_SZEIDL=0 -DENABLE_PAIRWISE=0 -DENABLE_LEXICOGRAPHIC=0 -DENABLE_CHAO_ET_AL_FUNCTIONAL_DIVERSITY=0 -DENABLE_SCHEINER_SPECIES_PHYLOGENETIC_FUNCTIONAL_DIVERSITY=0 -DENABLE_LEINSTER_COBBOLD_DIVERSITY=0 -DENABLE_FUNCTIONAL_EVENNESS=0 -DENABLE_FUNCTIONAL_DISPERSION=0 -DENABLE_FUNCTIONAL_DIVERGENCE_MODIFIED=0 -DENABLE_NON_DISPARITY_FUNCTIONS=1 -DENABLE_SHANNON_WEAVER_ENTROPY=1 -DENABLE_GOOD_ENTROPY=1 -DENABLE_RENYI_ENTROPY=1 -DENABLE_PATIL_TAILLIE_ENTROPY=1 -DENABLE_SIMPSON_INDEX=1 -DENABLE_SIMPSON_DOMINANCE_INDEX=1 -DENABLE_HILL_NUMBER_STANDARD=1 -DENABLE_HILL_EVENNESS=1 -DENABLE_BERGER_PARKER_INDEX=1 -DENABLE_JUNGE1994_PAGE20=1 -DENABLE_JUNGE1994_PAGE22=1 -DENABLE_BRILLOUIN_DIVERSITY=1 -DENABLE_MCINTOSH_INDEX=1 -DENABLE_SW_ENTROPY_OVER_LOG_N_SPECIES_PIELOU1975=1 -DENABLE_SW_E_HEIP=1 -DENABLE_SW_E_ONE_MINUS_D=1 -DENABLE_SW_E_ONE_OVER_LN_D_WILLIAMS1964=1 -DENABLE_SW_E_MINUS_LN_D_PIELOU1977=1 -DENABLE_SW_F_2_1_ALATALO1981=1 -DENABLE_SW_G_2_1_MOLINARI1989=1 -DENABLE_SW_E_BULLA1994=1 -DENABLE_SW_O_BULLA1994=1 -DENABLE_SW_E_MCI_PIELOU1969=1 -DENABLE_SW_E_PRIME_CAMARGO1993=1 -DENABLE_SW_E_VAR_SMITH_AND_WILSON1996_ORIGINAL=1 -DENABLE_TIMINGS=0 -DENABLE_ITERATIVE_DISTANCE_COMPUTATION=0 -DENABLE_MULTITHREADED_ROW_GENERATION=1 -DENABLE_MULTITHREADED_MATRIX_GENERATION=1 -DENABLE_SENTENCE_COUNT_RECOMPUTE_STEP=1 -DSENTENCE_COUNT_RECOMPUTE_STEP=4096 -DENABLE_DOCUMENT_COUNT_RECOMPUTE_STEP=1 -DDOCUMENT_COUNT_RECOMPUTE_STEP=1 -DINPUT_PATH=\"measurement_files.txt\" -DOUTPUT_PATH=\"measurement_output.tsv\" -DW2V_PATH=\"/home/esteve/Documents/thesis/other_repos/word2vec/bin/MWE_S2S_IT_11GB_100d_skip-gram.bin\" -DTARGET_COLUMN=UD_MWE -o bin/main_measurement src/main_measurement.c -lm -pthread
src/main_measurement.c: In function ‘apply_diversity_functions_to_graph’:
src/main_measurement.c:250:5: error: too few arguments to function ‘distance_row_from_graph_multithread’
     distance_row_from_graph_multithread(g, i_index, vector);
     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from src/main_measurement.c:33:0:
src/include/graph.h:259:9: note: declared here
 int32_t distance_row_from_graph_multithread(const struct graph* g, const uint64_t i, float* vector, const int16_t num_row_threads){
         ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
src/main_measurement.c:301:7: error: too few arguments to function ‘distance_matrix_from_graph_multithread’
    if(distance_matrix_from_graph_multithread(g, &m) != 0){
       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from src/main_measurement.c:33:0:
src/include/graph.h:328:9: note: declared here
 int32_t distance_matrix_from_graph_multithread(struct graph* g, struct matrix* m, const int16_t num_matrix_threads){
         ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
src/main_measurement.c:544:5: error: too few arguments to function ‘shannon_weaver_entropy_from_graph’
     shannon_weaver_entropy_from_graph(g, &res);
     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from src/main_measurement.c:36:0:
src/include/dfunctions.h:47:6: note: declared here
 void shannon_weaver_entropy_from_graph(const struct graph* const g, double* res_entropy, double* res_hill_number){
      ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
src/main_measurement.c:155:21: error: incompatible type for argument 3 of ‘renyi_entropy_from_graph’
 #define RENYI_ALPHA 2.0
                     ^
src/main_measurement.c:560:39: note: in expansion of macro ‘RENYI_ALPHA’
     renyi_entropy_from_graph(g, &res, RENYI_ALPHA);
                                       ^~~~~~~~~~~
In file included from src/main_measurement.c:36:0:
src/include/dfunctions.h:65:6: note: expected ‘double *’ but argument is of type ‘double’
 void renyi_entropy_from_graph(const struct graph* const g, double* res_entropy, double* res_hill_number, double alpha){
      ^~~~~~~~~~~~~~~~~~~~~~~~
src/main_measurement.c:560:5: error: too few arguments to function ‘renyi_entropy_from_graph’
     renyi_entropy_from_graph(g, &res, RENYI_ALPHA);
     ^~~~~~~~~~~~~~~~~~~~~~~~
In file included from src/main_measurement.c:36:0:
src/include/dfunctions.h:65:6: note: declared here
 void renyi_entropy_from_graph(const struct graph* const g, double* res_entropy, double* res_hill_number, double alpha){
      ^~~~~~~~~~~~~~~~~~~~~~~~
src/main_measurement.c:156:29: error: incompatible type for argument 3 of ‘patil_taillie_entropy_from_graph’
 #define PATIL_TAILLIE_ALPHA 1.0
                             ^
src/main_measurement.c:568:47: note: in expansion of macro ‘PATIL_TAILLIE_ALPHA’
     patil_taillie_entropy_from_graph(g, &res, PATIL_TAILLIE_ALPHA);
                                               ^~~~~~~~~~~~~~~~~~~
In file included from src/main_measurement.c:36:0:
src/include/dfunctions.h:79:6: note: expected ‘double *’ but argument is of type ‘double’
 void patil_taillie_entropy_from_graph(const struct graph* const g, double* res_entropy, double* res_hill_number, double alpha){
      ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
src/main_measurement.c:568:5: error: too few arguments to function ‘patil_taillie_entropy_from_graph’
     patil_taillie_entropy_from_graph(g, &res, PATIL_TAILLIE_ALPHA);
     ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from src/main_measurement.c:36:0:
src/include/dfunctions.h:79:6: note: declared here
 void patil_taillie_entropy_from_graph(const struct graph* const g, double* res_entropy, double* res_hill_number, double alpha){
      ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
src/main_measurement.c: In function ‘measurement’:
src/main_measurement.c:932:7: error: too few arguments to function ‘create_jsonl_document_iterator’
    if(create_jsonl_document_iterator(&jdi, input_paths[i]) != 0){
       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from src/main_measurement.c:39:0:
src/include/jsonl/parser.h:141:9: note: declared here
 int32_t create_jsonl_document_iterator(struct jsonl_document_iterator* jdi, const char* file_name, const char* const content_key){
         ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
make: *** [makefile:92: measurement_standard] Error 1
```