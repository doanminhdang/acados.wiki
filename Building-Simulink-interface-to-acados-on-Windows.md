Work in progress

Workflow: use legacy_code tool, specify the library, then generate the S-function wrapper, compile it and generate Simulink block for the S-function.

Current status:

- don't have the combined header file for the library

- need to check if we need .dll file, or just .lib file (but acados is building libacados.a file for Windows)

- the library file still contains errors when Matlab load

Useful resources:

https://de.mathworks.com/help/simulink/sfg/integrating-existing-c-functions-into-simulink-models-with-the-legacy-code-tool.html

https://de.mathworks.com/matlabcentral/fileexchange/44197-calling-shared-libraries-from-simulink?focused=7978177&tab=example

---

Some errors:

[~,~] = loadlibrary(['libacados.a',system_dependent('GetSharedLibExt'),'acados.h']);

`Error using loadlibrary`

`Could not find file libacados.a.dllacados.`

`def_math_acados_lib = legacy_code('initialize')`

`def_math_acados_lib.SourceFiles = {'test_twonorm.c'};`

`def_math_acados_lib.HostLibFiles = {'libacados.a', 'libblasfeo.a'}`

`def_math_acados_lib.HeaderFiles={'math.h','types.h','acados.h'}`

`def_math_acados_lib.SFunctionName = 'test_twonorm_lib'`

`def_math_acados_lib.OutputFcnSpec = 'double y1 = test_twonormv(int16 u1, double u2[])';`

`legacy_code('sfcn_cmex_generate', def_math_acados_lib);`

`legacy_code('compile', def_math_acados_lib);`

Now get errors.

> libacados.a(math.c.obj) : error LNK2019: unresolved external symbol d_eye referenced in function
> padeapprox
> libblasfeo.a(d_aux_ext_dep_lib.c.obj) : error LNK2019: unresolved external symbol printf referenced in
> function d_print_mat
> libblasfeo.a(d_aux_ext_dep_lib.c.obj) : error LNK2019: unresolved external symbol fprintf referenced in
> function d_print_to_file_mat