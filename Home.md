Welcome to the acados wiki!
====== UPLOAD test_ocp_qp_hpmpc TO MICROCONTROLLER USING "Code Composer Studio" ======

A. UPLOAD PROGRAM TO MICROCONTROLLER USING Code Composer Studio

1. Create a new project in CCS
- right-click Project Explore -> New -> New CCS Project
- Set target to the relevant TI device, in this guide, TM4C129ENCPDT is used
- Enter project name
- "Finish"

2. Copy files and code:
- Copy ".c" files and "include" folder from "~acados\experimental\dang\esp32\test_ocp_qp_hpmpc" to the new CCS project folder
(DO NOT copy main.c).
- Copy code from "test_ocp_qp_hpmpc.c" to "main.c" in the CSS project folder.
- Delete "test_ocp_qp_hpmpc.c"

3. Include necessary library paths:
- right-click Project Explore -> Properties -> Build -> ARM Compiler -> Include Options -> Add dir to #include search path -> Add
Then paste path to "include" folder to the box.

4. Edit code:
a) main.c:
- Comment line 23: #include <sys/time.h>
- Replace line 510 by: float tv0, tv1;
- Replace line 535, 536 by: double time = 0;
- Replace line 589, 590 by: double time_part_cond = 0;
- Command line 511, 518, 565, 572 which call function "gettimeofday"

b) print.c:
- Replace all "int_t" by "int"

c) timing.h:
- Comment line 26: #include <sys/stat.h>
- Comment line 27: #include <sys/time.h>
- Replace line 40 by: float tic;
- Replace line 41 by: float toc;
- Replace line 48 by: float temp;
- Replace line 48 -> 60 by: return 0;
- Replace line 44 by: t->tic = 0;

d) tools.c:
- Edit function "twonormv" (line 344):
define "int i;" outside the "for " command.

e) d_aux_extern_depend_lib.c:
- Comment line 39, 40, 41 which define function "posix_memalign"
- Replace 63, 217, 269 which call function "posix_memalign" by "int err = 0;"




B. PROBE MICROCONTROLLER CALCULATION PROCESS WITH "printf" COMMAND: 

1. Heap size:
In CCS, Heap size must be enough to allow "printf" command. Follow these step to change heap size:
right-click on the project -> Properties -> Build -> ARM Linker -> Basic Options -> Edit Heap size to be "0x400"

2. Result:
a) Array define:
"	int N = 5;
	int a[N];	"
does not work.
instead, define array by "int a[5];"

b) Array size:
- Array definition for a single array is limited to about 15 elements 
(a definition with higher number of element will stop the process)
- Array definition for more than one array is limited to even smaller number of elements
e.g.: 
"int a[15];" works, but
"	int a[15]
	int b[15]	"
will stop the process.

c) Two-dimension array:
- Two-dimension array cannot yet be defined with the current method using "d_zeros"




