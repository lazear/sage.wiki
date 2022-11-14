Sage allows you to specify both static and variable modifications to both peptides and proteins. The following syntax is used to specify modifications:

* `'^'`: peptide N-terminus
* `'$'`: peptide C-terminus
* `'['`: protein N-terminus
* `']'`: protein C-terminus

Combinations of variable modifications will be generated and applied to peptide sequences, followed by application of static modifications. For instance, applying a variable modification of 309.2 to cysteine, and a static modification of 57.0 to cysteine on the sequence `"SAGEC"` would result in the generation of two peptides:

* `"SAGEC[+309.2]"`
* `"SAGEC[+57.0]"`

By default, Sage will allow up to 2 variable modifications per peptide. This can be tuned using the `database.max_variable_mods` configuration option.
