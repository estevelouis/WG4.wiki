
# Compilation

## 2024.06.27 - comiplation failed with NATIVE=1 AVX=1
`make all OPTIM=1 COMPILER=GNU` works.

rm -r build ; make all NATIVE=1 AVX=1 OPTIM=1 COMPILER=GNU

```
INFO: Creating "\033[1m\033[32mbuild\033[0m"
INFO: Creating "\033[1m\033[32mbuild/cupt\033[0m"
INFO: Creating "\033[1m\033[32mbuild/jsonl\033[0m"
INFO: Creating "\033[1m\033[32mbuild/sorted_array\033[0m"
INFO: Creating "\033[1m\033[32mbuild/unicode\033[0m"
INFO: Creating "\033[1m\033[32mbuild/cfgparser\033[0m"
INFO: Creating "\033[1m\033[32mbuild/udpipe/interface\033[0m"
INFO: Building "\033[1m\033[32mbuild/cpu.o\033[0m" from "\033[1m\033[34msrc/target/cpu.c\033[0m"
INFO: Building "\033[1m\033[32mbuild/graph.o\033[0m" from "\033[1m\033[34msrc/target/graph.c\033[0m"
src/target/graph.c: In function ‘iterate_iterative_state_pairwise_from_graph_avx_thread’:
src/target/graph.c:1723:10: warning: AVX vector return without AVX enabled changes the ABI [-Wpsabi]
   __m256 avx_sum = _mm256_setzero_ps();
          ^~~~~~~
In file included from /usr/lib64/gcc/x86_64-suse-linux/7/include/immintrin.h:41:0,
                 from src/target/graph.c:29:
/usr/lib64/gcc/x86_64-suse-linux/7/include/avxintrin.h:1228:1: error: inlining failed in call to always_inline ‘_mm256_setzero_ps’: target specific option mismatch
 _mm256_setzero_ps (void)
 ^~~~~~~~~~~~~~~~~
src/target/graph.c:1723:10: note: called from here
   __m256 avx_sum = _mm256_setzero_ps();
          ^~~~~~~
In file included from /usr/lib64/gcc/x86_64-suse-linux/7/include/immintrin.h:41:0,
                 from src/target/graph.c:29:
/usr/lib64/gcc/x86_64-suse-linux/7/include/avxintrin.h:147:1: error: inlining failed in call to always_inline ‘_mm256_add_ps’: target specific option mismatch
 _mm256_add_ps (__m256 __A, __m256 __B)
 ^~~~~~~~~~~~~
src/target/graph.c:1727:13: note: called from here
     avx_sum = _mm256_add_ps(avx_sum, _mm256_loadu_ps(&(vector[j])));
     ~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /usr/lib64/gcc/x86_64-suse-linux/7/include/immintrin.h:41:0,
                 from src/target/graph.c:29:
/usr/lib64/gcc/x86_64-suse-linux/7/include/avxintrin.h:896:1: error: inlining failed in call to always_inline ‘_mm256_loadu_ps’: target specific option mismatch
 _mm256_loadu_ps (float const *__P)
 ^~~~~~~~~~~~~~~
src/target/graph.c:1727:15: note: called from here
     avx_sum = _mm256_add_ps(avx_sum, _mm256_loadu_ps(&(vector[j])));
               ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /usr/lib64/gcc/x86_64-suse-linux/7/include/immintrin.h:41:0,
                 from src/target/graph.c:29:
/usr/lib64/gcc/x86_64-suse-linux/7/include/avxintrin.h:902:1: error: inlining failed in call to always_inline ‘_mm256_storeu_ps’: target specific option mismatch
 _mm256_storeu_ps (float *__P, __m256 __A)
 ^~~~~~~~~~~~~~~~
src/target/graph.c:1733:3: note: called from here
   _mm256_storeu_ps(local_vec, avx_sum);
   ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
make: *** [makefile:311: build/graph.o] Error 1
```


## 2024.05.17 - UDpipe has no member names

`make measurement_standard` failed as unknown member names in UDpipe

```
In file included from src/include/udpipe_interface.cpp:1:0:
src/include/udpipe_interface.hpp:14:48: error: no ‘std::__cxx11::string& ufal::udpipe::pipeline::get_input()’ member function declared in class ‘ufal::udpipe::pipeline’
 std::string& ufal::udpipe::pipeline::get_input(){return input;}
                                                ^
src/include/udpipe_interface.hpp:15:49: error: no ‘std::__cxx11::string& ufal::udpipe::pipeline::get_tagger()’ member function declared in class ‘ufal::udpipe::pipeline’
 std::string& ufal::udpipe::pipeline::get_tagger(){return tagger;}
                                                 ^
src/include/udpipe_interface.hpp:16:49: error: no ‘std::__cxx11::string& ufal::udpipe::pipeline::get_parser()’ member function declared in class ‘ufal::udpipe::pipeline’
 std::string& ufal::udpipe::pipeline::get_parser(){return parser;}
                                                 ^
src/include/udpipe_interface.hpp:17:49: error: no ‘std::__cxx11::string& ufal::udpipe::pipeline::get_output()’ member function declared in class ‘ufal::udpipe::pipeline’
 std::string& ufal::udpipe::pipeline::get_output(){return output;}
                                                 ^
In file included from src/include/udpipe_interface.cpp:1:0:
src/include/udpipe_interface.hpp: In function ‘void udpipe_pipeline_print_global_info()’:
src/include/udpipe_interface.hpp:63:48: error: ‘class ufal::udpipe::pipeline’ has no member named ‘get_input’; did you mean ‘set_input’?
  std::cout << "get input:" << global_pipeline->get_input() << std::endl;
                                                ^~~~~~~~~
                                                set_input
src/include/udpipe_interface.hpp:64:49: error: ‘class ufal::udpipe::pipeline’ has no member named ‘get_tagger’; did you mean ‘set_tagger’?
  std::cout << "get tagger:" << global_pipeline->get_tagger() << std::endl;
                                                 ^~~~~~~~~~
                                                 set_tagger
src/include/udpipe_interface.hpp:65:49: error: ‘class ufal::udpipe::pipeline’ has no member named ‘get_parser’; did you mean ‘set_parser’?
  std::cout << "get parser:" << global_pipeline->get_parser() << std::endl;
                                                 ^~~~~~~~~~
                                                 set_parser
src/include/udpipe_interface.hpp:66:49: error: ‘class ufal::udpipe::pipeline’ has no member named ‘get_output’; did you mean ‘set_output’?
  std::cout << "get output:" << global_pipeline->get_output() << std::endl;
                                                 ^~~~~~~~~~
                                                 set_output
make: *** [makefile:149: obj_udpipe_interface] Error 1
```


## 2024.05.17 - undefined reference UDpipe

`make measurement_standard` broke after UDpipe feature is introduced. 

```
In file included from src/include/jsonl/parser.h:60:0,
                 from src/main_measurement.c:39:
src/include/sanitize.h: In function ‘sanitize_for_shell’:
src/include/sanitize.h:16:16: warning: comparison between signed and unsigned integer expressions [-Wsign-compare]
  for(i = 0 ; i < n ; i++){
                ^
src/include/sanitize.h:17:12: warning: comparison between signed and unsigned integer expressions [-Wsign-compare]
   if(j + 2 >= alloc_size){alloc_size += 1024; (*z) = realloc((*z), alloc_size * sizeof(char)); if((*z) == NULL){perror("failed to realloc\n"); return 1;}}
            ^~
/usr/lib64/gcc/x86_64-suse-linux/7/../../../../x86_64-suse-linux/bin/ld: /tmp/ccLxlGg4.o: in function `transform_to_pipes':
main_measurement.c:(.text+0x9d75): undefined reference to `udpipe_pipeline_process'
/usr/lib64/gcc/x86_64-suse-linux/7/../../../../x86_64-suse-linux/bin/ld: /tmp/ccLxlGg4.o: in function `launch_udpipe':
main_measurement.c:(.text+0x9da1): undefined reference to `udpipe_pipeline_process'
/usr/lib64/gcc/x86_64-suse-linux/7/../../../../x86_64-suse-linux/bin/ld: /tmp/ccLxlGg4.o: in function `iterate_document_current_token':
main_measurement.c:(.text+0x9eed): undefined reference to `udpipe_pipeline_process'
/usr/lib64/gcc/x86_64-suse-linux/7/../../../../x86_64-suse-linux/bin/ld: /tmp/ccLxlGg4.o: in function `main':
main_measurement.c:(.text.startup+0xc2e): undefined reference to `ensure_proper_udpipe_pipeline_size'
/usr/lib64/gcc/x86_64-suse-linux/7/../../../../x86_64-suse-linux/bin/ld: main_measurement.c:(.text.startup+0xdaa): undefined reference to `udpipe_pipeline_create_global'
/usr/lib64/gcc/x86_64-suse-linux/7/../../../../x86_64-suse-linux/bin/ld: main_measurement.c:(.text.startup+0xdb1): undefined reference to `udpipe_pipeline_print_global_info'
collect2: error: ld returned 1 exit status
make: *** [makefile:167: measurement_standard] Error 1
```



[x] Error: too few arguments or incompatible arguments when `make measurement_standard`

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