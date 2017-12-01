Work in progress

Workflow: use legacy_code tool, specify the library, then generate the S-function wrapper, compile it and generate Simulink block for the S-function.

Current status:

- don't have the combined header file for the library

- need to check if we need .dll file, or just .lib file (but acados is building libacados.a file for Windows)

- the library file still contains errors when Matlab load

Useful resources:

https://de.mathworks.com/help/simulink/sfg/integrating-existing-c-functions-into-simulink-models-with-the-legacy-code-tool.html

https://de.mathworks.com/matlabcentral/fileexchange/44197-calling-shared-libraries-from-simulink?focused=7978177&tab=example