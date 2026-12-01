Compile parallel version of program (programP):

cc -std=c17 -D_POSIX_C_SOURCE=200809L -O2 -ffp-contract=off -fopenmp image_parallel.c api.c reference_parallel.c -lm -o programP

Usage:

./programP output_directory [inputs] num_threads

Note that output_directory must already be created, otherwise the program will not do anything.
