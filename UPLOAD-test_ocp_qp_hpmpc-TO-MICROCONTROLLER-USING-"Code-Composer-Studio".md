====== UPLOAD test_ocp_qp_hpmpc TO MICROCONTROLLER USING "Code Composer Studio" ======

A. UPLOAD PROGRAM TO MICROCONTROLLER USING Code Composer Studio

1. Create a new project in CCS
- right-click Project Explore -> New -> New CCS Project.
- Set target to the relevant TI device, in this guide, TM4C129ENCPDT is used.
- Enter project name.
- "Finish".

2. Copy files and code:
- Copy ".c" files and "include" folder from "~acados\experimental\dang\esp32\test_ocp_qp_hpmpc" to the new CCS project folder.
(DO NOT copy main.c).
- Copy code from "test_ocp_qp_hpmpc.c" to "main.c" in the CSS project folder.
- Delete "test_ocp_qp_hpmpc.c".

3. Include necessary library paths:
- right-click Project Explore -> Properties -> Build -> ARM Compiler -> Include Options -> Add dir to #include search path -> Add.
Then paste path to "include" folder to the box.

4. Edit code:

a) main.c:
- Comment line 23: #include <sys/time.h>
- Replace line 510 by: float tv0, tv1;
- Replace line 535, 536 by: double time = 0;
- Replace line 589, 590 by: double time_part_cond = 0;
- Command line 511, 518, 565, 572 which call function "gettimeofday".

b) print.c:
- Replace all "int_t" by "int".
- Then replace all the "int" variable definition within "for" loops by a definition outside the loops at the begin of relative function.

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




C. SOLVING d_zeros PROBLEM: 

1. Heap size:
The heap size that is enough for "printf" is not enough for working with arrays defined with "d_zeros". Follow these step to change heap size:
right-click on the project -> Properties -> Build -> ARM Linker -> Basic Options -> Edit Heap size to be "0x3fa00" (~256kB)

2. Array size:
The cortexm4 stucks at lines that define _nx.nx_ matrix. _nx_ is originally 8. The problem can be solved by reducing _nx_ to 6. _nb_ will be reduces from 11 to 9 accordingly.

3. Result:

_work space size: 82948 bytes_

_ACADOS status: maximum number of iterations reached_

_u = _
 _-0.49885  -0.49926  -0.49886 _

 _-0.49885   0.11888  -0.49878 _

 _-0.49879   0.50000  -0.49868 _

 _-0.49869   0.49896  -0.49867 _

 _-0.49860   0.49985  -0.49877 _

 _-0.49855   0.49904  -0.49889 _

 _-0.49853   0.49697  -0.49890 _

 _-0.49848   0.49819  -0.49879 _

 _-0.49832   0.49982  -0.49864 _

 _-0.49806   0.49813  -0.49852 _

 _-0.49787   0.49750  -0.49846 _

 _-0.49822   0.49973  -0.49850 _

 _-0.49927   0.49913  -0.49853 _

 _-0.38054   0.49881  -0.49811 _

  _0.03551   0.49967   0.37832 _


_x = _


  _1.39435   0.21212   0.22631   0.04813  -0.17409   0.67980 _

  _1.16657   0.25196   0.16159  -0.14194  -0.21893   0.57697 _

  _0.95658   0.17838   0.13081  -0.15448  -0.19427   0.27110 _

  _0.78304   0.15021   0.10791  -0.16230  -0.17334   0.00023 _

  _0.64154   0.12841   0.08912  -0.16449  -0.15535  -0.23520 _

  _0.52629   0.11247   0.07388  -0.16566  -0.14032  -0.43555 _

  _0.43255   0.09965   0.06151  -0.16632  -0.12870  -0.60424 _

  _0.35627   0.08963   0.05142  -0.16681  -0.12003  -0.74717 _

  _0.29412   0.08150   0.04314  -0.16718  -0.11533  -0.86974 _

  _0.24325   0.07430   0.03615  -0.16773  -0.11947  -0.98020 _

  _0.20068   0.06757   0.02962  -0.16920  -0.14370  -1.09837 _

  _0.16259   0.05972   0.02208  -0.17318  -0.21779  -1.26890 _

  _0.12230   0.04588   0.01007  -0.18364  -0.42422  -1.60228 _

  _0.07916   0.01582  -0.01539  -0.15563  -0.97891  -2.39227 _

  _0.02894  -0.02889   0.02900  -0.02887  -2.43072  -3.99623 _


 _inf norm res: 5.844478e-02, 6.009103e-01, 2.922239e-02, 5.537372e+03, 1.102385e+02_

 _Average solution time over 10 runs: 0.00e+00 seconds_



_work space size: 120236 bytes_