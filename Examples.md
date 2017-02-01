### Finding files
Searching on Windows can be painful, let's search Program Files, Program Files (x86), and Program Data for DLL files.

`walk -d -t 1 C:\ | xo -i Prog | walk -f - | xo dll\n` 