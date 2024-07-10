---
title: BEAST Command-Line Options
permalink: command_line.html
sidebar: beast_sidebar
tags: [reference, tutorial]
keywords: software, beast
author: Andrew Rambaut
last_updated: July 10, 2024
summary: 
toc: true
folder: beast
---

If you run BEAST from the command-line with the `-help` option you will get a long list of possible command-line options. This page will provide more detailed explanations of most of them.
              
## General

#### `-version`
Print the version and credits and stop

#### `-help` 
Print this information and stop

#### `-working` 
Change working directory to input file's directory
#### `-seed <number>` 
Specify a random number generator seed
#### `-prefix <string>` 
Specify a prefix for all output log filenames
#### `-overwrite` 
Allow overwriting of log files
#### `-citations_file <file name>`
Specify a filename to write a citation list to
#### `-citations_off`
Turn off writing citations to file
#### `-plugins_dir <path>`
Specify a directory to load plugins from, multiple can be separated with ':'

### XML parsing
#### `-ignore_versions` 
Ignore mismatches between XML and BEAST versions
#### `verbose` 
Give verbose XML parsing messages.
This will provide more extensive messages when parsing an XML file which may be useful for finding an issue but generally not.
#### `warnings`
Show warning messages about BEAST XML file
#### `strict`
Fail on non-conforming BEAST XML file

### Graphical user-interface
#### `-window` 
Provide a console window
#### `-options` 
Display an options dialog
     
### Performance
#### `-errors` 
Specify maximum number of numerical errors before stopping
#### `-threads` 
The maximum number of computational threads to use (default auto)
#### `-tests` 
The number of full evaluation tests to perform (default 1000)
#### `-threshold` 
Full evaluation test threshold (default 0.1)
#### `-show_operators` 
Print transition kernel performance to file
#### `-adaptation_off` 
Don't adapt operator sizes
#### `-adaptation_target` 
Target acceptance rate for adaptive operators (default 0.234)
#### `-pattern_compression` 
Site pattern compression mode (default unique)
            
### Esoteric
#### `-fail_threads` 
Exit with error on uncaught exception in thread.
#### `-java` 
Use Java implementations of the core likelihood calculations, no native implementations. As there are no java implementations since the introduction of BEAGLE this will not do anything.
      
### BEAGLE
#### `-beagle` 
Use BEAGLE library if available (default on)
#### `-beagle_info` 
BEAGLE: show information on available resources
#### `-beagle_auto` 
BEAGLE: automatically select fastest resource for analysis
#### `-beagle_order` 
BEAGLE: set order of resource use
#### `-beagle_instances` 
BEAGLE: divide site patterns amongst instances
#### `-beagle_multipartition` 
BEAGLE: use multipartition extensions if available (default auto)
#### `-beagle_CPU` 
BEAGLE: use CPU instance
#### `-beagle_GPU` 
BEAGLE: use GPU instance if available
#### `-beagle_SSE` 
BEAGLE: use SSE extensions if available
#### `-beagle_SSE_off` 
BEAGLE: turn off use of SSE extensions
#### `-beagle_threading_off` 
BEAGLE: turn off multi-threading for a CPU instance
#### `-beagle_threads` 
BEAGLE: manually set number of threads per CPU instance (default auto)
#### `-beagle_cuda` 
BEAGLE: use CUDA parallization if available
#### `-beagle_opencl` 
BEAGLE: use OpenCL parallization if available
#### `-beagle_single` 
BEAGLE: use single precision if available
#### `-beagle_double` 
BEAGLE: use double precision if available
#### `-beagle_async` 
BEAGLE: use asynchronous kernels if available
#### `-beagle_low_memory` 
BEAGLE: use lower memory pre-order traversal kernels
#### `-beagle_extra_buffer_count` 
BEAGLE: reserve extra transition matrix buffers for convolutions
#### `-beagle_scaling` 
BEAGLE: specify scaling scheme to use
#### `-beagle_delay_scaling_off` 
BEAGLE: don't wait until underflow for scaling option
#### `-beagle_rescale` 
BEAGLE: frequency of rescaling (dynamic scaling only)

### Parallel    
#### `-mpi` 
Use MPI rank to label output
#### `-particles` 
Specify a folder of particle start states
#### `-mc3_chains` 
number of chains
#### `-mc3_delta` 
temperature increment parameter
#### `-mc3_temperatures` 
a comma-separated list of the hot chain temperatures
#### `-mc3_swap` 
frequency at which chains temperatures will be swapped
#### `-mc3_scheme` 
Specify parallel tempering swap scheme

### Checkpointing
#### `-load_state` 
Specify a filename to load a saved state from
#### `-save_stem` 
Specify a stem for the filenames to save states to
#### `-save_at` 
Specify a state at which to save a state file
#### `-save_time` 
Specify a length of time after which to save a state file
#### `-save_every` 
Specify a frequency to save the state file
#### `-save_state` 
Specify a filename to save state to
#### `-full_checkpoint_precision` 
Use hex-encoded doubles in checkpoint files
#### `-force_resume` 
Force resuming from a saved state


{% include links.html %}