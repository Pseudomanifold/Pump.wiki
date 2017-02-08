You have read [Your first workflow](Your-first-workflow) and are now starved for more knowledge? Let's briefly talk about how to create your own workflows. We have already discussed the syntax of the workflow files, but what we did not yet discuss is how `Pump` is capable of knowing what the inputs and outputs of a program are.

To this end, `Pump` expects a program to react to the `--description` flag on the command-line. If this flag is present, the program *must* answer in the following format:

    name:   <NAME OF THE PROGRAM>
    input:  <INPUT FILE 1>
    input:  <INPUT FILE 2>
    ...
    output: <OUTPUT FILE 1>
    output: <OUTPUT FILE 2>
    ...

`Pump` expects the program to read the input files in the order specified and create the output files in the order specified. For example, the output of the `pass_data` example application is

    name: pass_data
    input: pass_data.in
    output: pass_data.out

You may use any other `key: value` pair, but `Pump` will only parse `name`, `input`, and `output`.

If your program does not follow this convention it cannot be directly used with `Pump`&mdash;for this purpose, the `harness` utility is provided. See [Using harnesses](Using-harnesses) for more information.